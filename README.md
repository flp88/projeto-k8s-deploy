# Implantação de Aplicação Fullstack no Kubernetes (Kind)

Projeto de implantação de uma aplicação fullstack de gerenciamento de mensagens (**React + Flask + PostgreSQL**) em um cluster **Kubernetes local utilizando Kind**, com separação de namespaces, alta disponibilidade, persistência de dados e roteamento externo via NGINX Ingress Controller.

## Integrante da Equipe

- **Nome:** Felipe da Silva Oliveira
- **Matrícula:** 20241380003

---

## Arquitetura da Solução

O cluster Kind é provisionado com **3 nós** (`1 control-plane` e `2 workers`) e mapeamento das portas `80` e `443` para o host local:

- **Namespace `mensagens-app`**:
  - **Frontend (`frontend`)**: Deployment com **2 réplicas** distribuídas entre os dois nós workers, servindo a interface React via NGINX (`flpso/mensagens-frontend:latest`), exposto internamente pelo Service `frontend-service` (ClusterIP, porta `80`).
  - **Backend (`backend`)**: Deployment com **2 réplicas** distribuídas entre os dois nós workers, executando a API REST em Python/Flask com Gunicorn (`flpso/mensagens-backend:latest`), exposto internamente pelo Service `backend-service` (ClusterIP, porta `5000`).
  - **ConfigMap & Secret (`backend-config` / `backend-secret`)**: Injetam variáveis de ambiente não sensíveis (`DB_HOST`, `DB_PORT`, `DB_NAME`, `API_HOST`, `API_PORT`) e credenciais (`DB_USER`, `DB_PASSWORD`).
  - **Probes de Saúde**: `readinessProbe` e `livenessProbe` configuradas nos Deployments de frontend (`/`) e backend (`/api/health`).
  - **Ingress (`mensagens-ingress`)**: Gerenciado pelo NGINX Ingress Controller, roteando `http://felipeoliveira.com.br/` para o frontend e `http://felipeoliveira.com.br/api` para o backend.

- **Namespace `mensagens-db`**:
  - **Banco de Dados (`postgres`)**: StatefulSet (`postgres:15`) com `readinessProbe` (`pg_isready`), credenciais isoladas via Secret (`postgres-secret`) e Service `postgres-service` (ClusterIP, porta `5432`), acessado entre namespaces via DNS interno `postgres-service.mensagens-db.svc.cluster.local`.
  - **Persistência (`postgres-pvc`)**: PersistentVolumeClaim de `1Gi` (`ReadWriteOnce`) garantindo retenção dos registros mesmo após exclusão do pod `postgres-0` ou reinicialização dos nós do cluster.

### Imagens Públicas no Docker Hub

- **Backend:** [`flpso/mensagens-backend:latest`](https://hub.docker.com/r/flpso/mensagens-backend)
- **Frontend:** [`flpso/mensagens-frontend:latest`](https://hub.docker.com/r/flpso/mensagens-frontend)

---

## Estrutura do Repositório

```text
projeto-k8s-deploy/
├── namespace.yaml
├── frontend/
│   └── deployment.yaml
├── backend/
│   ├── deployment.yaml
│   ├── configmap.yaml
│   └── secret.yaml
├── database/
│   ├── statefulset.yaml
│   ├── secret.yaml
│   └── pvc.yaml
├── ingress/
│   └── ingress.yaml
└── README.md
```

---

## Passo a Passo para Replicar o Cenário em Outro Computador

Siga os passos abaixo em qualquer máquina Linux/macOS/WSL2 para levantar o ambiente completo do zero.

### 1. Instalar Pré-requisitos

Certifique-se de ter **Docker**, **Kind** e **kubectl** instalados e com o serviço do Docker em execução:

```bash
docker --version
kind --version
kubectl version --client
```

> Caso não tenha o `kind` ou `kubectl` instalados (Linux x86_64):
> ```bash
> curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64 && chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
> curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" && chmod +x ./kubectl && sudo mv ./kubectl /usr/local/bin/kubectl
> ```

### 2. Clonar este Repositório

```bash
git clone https://github.com/flp88/projeto-k8s-deploy.git
cd projeto-k8s-deploy
```

### 3. Criar o Cluster Kind (1 Control-Plane + 2 Workers)

Gere o arquivo de configuração `kind-config.yaml` mapeando as portas `80` e `443` para o host e crie o cluster:

```bash
cat <<EOF> kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
EOF

kind create cluster --name meu-cluster --config kind-config.yaml
kubectl get nodes
```

### 4. Instalar e Configurar o NGINX Ingress Controller

Instale o controlador oficial para Kind e fixe-o no nó `control-plane` (onde a porta `80` está mapeada para o host):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

kubectl patch deployment ingress-nginx-controller -n ingress-nginx \
  --type="json" \
  -p='[{"op": "add", "path": "/spec/template/spec/nodeSelector/kubernetes.io~1hostname", "value": "meu-cluster-control-plane"}]'

kubectl rollout status deployment/ingress-nginx-controller -n ingress-nginx --timeout=120s
```

### 5. Aplicar os Manifestos da Aplicação

Crie os namespaces e implante banco de dados, backend, frontend e Ingress (as imagens públicas serão baixadas automaticamente do Docker Hub `flpso/`):

```bash
kubectl apply -f namespace.yaml
kubectl apply -f database/
kubectl apply -f backend/
kubectl apply -f frontend/
kubectl apply -f ingress/
```

Aguarde todos os pods ficarem `1/1 Running`:

```bash
kubectl get pods -n mensagens-db
kubectl get pods -n mensagens-app -o wide
```

### 6. Mapear o Domínio Local (`/etc/hosts`)

Adicione o domínio `felipeoliveira.com.br` apontando para `127.0.0.1`:

```bash
grep -q "felipeoliveira.com.br" /etc/hosts || echo "127.0.0.1 felipeoliveira.com.br" | sudo tee -a /etc/hosts
```

### 7. Testar e Acessar a Aplicação

Valide a API pelo terminal:

```bash
curl -i http://felipeoliveira.com.br/api/health
curl -X POST http://felipeoliveira.com.br/api/mensagens -H "Content-Type: application/json" -d '{"texto":"Olá Kubernetes!"}'
curl http://felipeoliveira.com.br/api/mensagens
```

Acesse também pelo navegador em **`http://felipeoliveira.com.br`**.

---

## Validação de Persistência de Dados

Para comprovar que o banco de dados mantém os registros após falhas de pod ou reinicialização do cluster:

1. **Recriação do pod do PostgreSQL:**
   ```bash
   kubectl delete pod postgres-0 -n mensagens-db
   kubectl wait --for=condition=ready pod/postgres-0 -n mensagens-db --timeout=90s
   curl http://felipeoliveira.com.br/api/mensagens
   ```
2. **Reinicialização dos nós do cluster Kind:**
   ```bash
   docker restart meu-cluster-control-plane meu-cluster-worker meu-cluster-worker2
   curl http://felipeoliveira.com.br/api/mensagens
   ```

---

## Limpeza do Ambiente (Opcional)

Para remover completamente o cluster local após os testes:

```bash
kind delete cluster --name meu-cluster
```
