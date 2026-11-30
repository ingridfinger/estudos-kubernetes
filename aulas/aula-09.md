# ☸️ Aula 09 — Namespaces

> 🌷 Aprendendo a organizar e separar recursos dentro de um cluster Kubernetes.

---

## 🩷 1. O que são Namespaces?

Um **Namespace** é um recurso do Kubernetes que permite dividir logicamente um cluster em diferentes espaços de trabalho.

Ele facilita a organização e o gerenciamento dos recursos, permitindo separar aplicações, equipes e ambientes sem a necessidade de criar um cluster diferente para cada um.

Por exemplo, podemos utilizar um único cluster para manter três ambientes:

- `desenvolvimento`: destinado às aplicações em desenvolvimento;
- `teste`: destinado à validação das aplicações;
- `producao`: destinado às aplicações em funcionamento.

### 🌸 Por que utilizar Namespaces?

- **Organização:** separa recursos de diferentes aplicações e equipes.
- **Separação de ambientes:** permite organizar desenvolvimento, teste e produção.
- **Gerenciamento:** facilita a consulta e administração dos recursos.
- **Controle de acesso:** pode ser combinado com RBAC para definir permissões diferentes.
- **Limitação de recursos:** permite utilizar ResourceQuota e LimitRange para controlar o consumo de recursos.

### ⚠️ Namespaces não representam isolamento completo!

Namespaces realizam uma separação lógica dos recursos, mas não garantem isolamento completo entre aplicações.

Por exemplo, Pods de Namespaces diferentes ainda podem se comunicar pela rede, dependendo da configuração do cluster.

Para controlar essa comunicação, podemos utilizar recursos como **NetworkPolicies**.

## 🧩 2. Namespaces padrão do Kubernetes

Um cluster Kubernetes possui alguns Namespaces que são criados automaticamente.

| Namespace | Finalidade |
| :--- | :--- |
| `default` | Utilizado quando nenhum outro Namespace é especificado. |
| `kube-system` | Armazena recursos e componentes internos do Kubernetes. |
| `kube-public` | Destinado a informações que podem ser acessadas publicamente, conforme as permissões. |
| `kube-node-lease` | Armazena objetos Lease utilizados para acompanhar a disponibilidade dos Nodes. |

Durante nossa prática, também encontramos o Namespace:

- `local-path-storage`: utilizado pelo provisionador de armazenamento local do cluster.

### 🔍 Consultando os Namespaces

Para listar todos os Namespaces:

```powershell
kubectl get namespaces
```

Também podemos utilizar a forma abreviada:

```powershell
kubectl get ns
```

Para visualizar informações detalhadas de um Namespace:

```powershell
kubectl describe namespace default
```

### Entendendo o resultado

O comando `describe` apresenta informações como:

- `Name`: nome do Namespace;
- `Labels`: identificações associadas ao recurso;
- `Annotations`: anotações configuradas;
- `Status`: situação atual do Namespace;
- `ResourceQuota`: informações sobre limites de consumo;
- `LimitRange`: informações sobre limites individuais dos recursos.

## 🛠️ 3. Criando Namespaces

Para criar um Namespace, utilizamos:

```powershell
kubectl create namespace NOME
```

Durante a prática, criamos três ambientes:

```powershell
kubectl create namespace desenvolvimento
kubectl create namespace teste
kubectl create namespace producao
```

Depois, verificamos se foram criados corretamente:

```powershell
kubectl get namespaces
```

Os três apareceram com o status `Active`, indicando que estavam ativos e disponíveis para receber recursos.

## 📦 4. Trabalhando com recursos em Namespaces

Depois de criar os Namespaces, começamos a distribuir nossos Pods entre os diferentes ambientes.

### 🐳 Criando Pods

Utilizamos a imagem `nginx:1.28` para criar um Pod em cada Namespace.

**Ambiente de desenvolvimento:**

```powershell
kubectl run nginx-dev --image=nginx:1.28 -n desenvolvimento
```

**Ambiente de teste:**

```powershell
kubectl run nginx-teste --image=nginx:1.28 -n teste
```

**Ambiente de produção:**

```powershell
kubectl run nginx-prod --image=nginx:1.28 -n producao
```

### 🔍 Entendendo o comando

| Parte | Função |
| :--- | :--- |
| `kubectl run` | Cria um Pod. |
| `nginx-dev` | Nome do Pod. |
| `--image=nginx:1.28` | Define a imagem utilizada. |
| `-n desenvolvimento` | Define o Namespace onde o Pod será criado. |

A opção `-n` é a forma abreviada de `--namespace`.

### Consultando Pods por Namespace

Para listar os Pods de um ambiente específico:

```powershell
kubectl get pods -n desenvolvimento
```

```powershell
kubectl get pods -n teste
```

```powershell
kubectl get pods -n producao
```

Cada comando apresenta somente os Pods pertencentes ao Namespace informado.

### 🌐 Consultando todos os Pods do cluster

Também podemos visualizar os Pods de todos os Namespaces com um único comando:

```powershell
kubectl get pods -A
```

A opção `-A` significa `--all-namespaces`.

Nesse caso, a saída apresenta uma coluna adicional chamada `NAMESPACE`, permitindo identificar a qual ambiente cada Pod pertence.

Durante nossa prática, encontramos:

| Namespace | Pod |
| :--- | :--- |
| `desenvolvimento` | `nginx-dev` |
| `teste` | `nginx-teste` |
| `producao` | `nginx-prod` |

Também visualizamos os Pods de infraestrutura em `kube-system` e `local-path-storage`.

## ⚙️ 5. Configurando o Namespace padrão

Até aqui, utilizamos `-n` para informar o Namespace em cada comando.

Entretanto, quando precisamos trabalhar frequentemente em um mesmo ambiente, podemos configurar um Namespace padrão para o contexto atual.

### 🔍 Verificando o contexto atual

Primeiro, consultamos o contexto utilizado pelo kubectl:

```powershell
kubectl config current-context
```

Durante nossa prática, o contexto atual era:

```text
docker-desktop
```

Para verificar o Namespace configurado nesse contexto:

```powershell
kubectl config view --minify --output 'jsonpath={..namespace}'
```

Caso nenhum Namespace esteja configurado explicitamente, o Kubernetes utiliza `default`.

### Alterando o Namespace padrão

Para definir `desenvolvimento` como o Namespace padrão do contexto atual:

```powershell
kubectl config set-context --current --namespace=desenvolvimento
```

Resultado:

```text
Context "docker-desktop" modified.
```

Depois, verificamos novamente:

```powershell
kubectl config view --minify --output 'jsonpath={..namespace}'
```

Resultado:

```text
desenvolvimento
```

### 🌸 O que mudou?

Antes de configurar o Namespace padrão, o comando:

```powershell
kubectl get pods
```

consultava os Pods do Namespace `default`.

Depois da alteração, o mesmo comando passou a consultar automaticamente o Namespace `desenvolvimento`.

Não precisamos mais informar `-n desenvolvimento` em todos os comandos.

**Importante:** essa alteração não move os recursos entre Namespaces. Ela apenas modifica o Namespace utilizado automaticamente pelo kubectl quando nenhum outro é especificado.

### Consultando outro Namespace

Mesmo com `desenvolvimento` configurado como padrão, podemos consultar outro ambiente normalmente:

```powershell
kubectl get pods -n teste
```

### Retornando ao Namespace default

Para voltar à configuração padrão:

```powershell
kubectl config set-context --current --namespace=default
```

## 🗑️ 6. Excluindo Namespaces

Também aprendemos a remover Namespaces que não são mais necessários.

Para excluir um Namespace, utilizamos:

```powershell
kubectl delete namespace NOME
```

Durante nossa prática, escolhemos excluir o ambiente `teste`, preservando os ambientes de desenvolvimento e produção.

Primeiro, verificamos os Pods existentes:

```powershell
kubectl get pods -n teste
```

Depois, executamos:

```powershell
kubectl delete namespace teste
```

Resultado:

```text
namespace "teste" deleted
```

Ao consultar novamente os recursos:

```powershell
kubectl get pods -n teste
```

Recebemos:

```text
No resources found in teste namespace.
```

Isso aconteceu porque, ao excluir um Namespace, os recursos namespaced pertencentes a ele também são excluídos.

### ⚠️ Atenção!

A exclusão de um Namespace pode remover recursos como:

- Pods;
- Deployments;
- ReplicaSets;
- Services;
- ConfigMaps;
- Secrets;
- PersistentVolumeClaims.

Recursos de escopo do cluster, como Nodes e PersistentVolumes, não são excluídos simplesmente por pertencerem a esse Namespace, pois não pertencem a um Namespace.

Por isso, é importante ter cuidado antes de executar esse comando.

## 🔎 7. Conferindo o estado final do cluster

Depois de excluir o Namespace `teste`, verificamos novamente os Namespaces:

```powershell
kubectl get namespaces
```

O ambiente `teste` não apareceu mais na listagem.

Em seguida, consultamos todos os Pods:

```powershell
kubectl get pods -A
```

Confirmamos que:

- `nginx-dev` continuava funcionando em `desenvolvimento`;
- `nginx-prod` continuava funcionando em `producao`;
- Os componentes internos do Kubernetes continuavam ativos;
- O Namespace `teste` havia sido removido.

Isso demonstrou que a exclusão de um Namespace não afeta os recursos pertencentes aos outros Namespaces.

## 📝 8. Resumo da aula

- ☸️ Namespaces permitem organizar logicamente os recursos de um cluster Kubernetes.
- 🧩 Um único cluster pode possuir diferentes Namespaces.
- 🌸 Os principais Namespaces padrão são `default`, `kube-system`, `kube-public` e `kube-node-lease`.
- 🛠️ `kubectl create namespace` cria um Namespace.
- 🔎 `kubectl get namespaces` lista os Namespaces existentes.
- 📦 `kubectl get pods -n NOME` consulta Pods de um Namespace específico.
- 🌐 `kubectl get pods -A` lista Pods de todos os Namespaces.
- ⚙️ `kubectl config set-context` permite configurar o Namespace padrão do contexto atual.
- 🗑️ `kubectl delete namespace` exclui um Namespace e seus recursos namespaced.
- 🔐 Namespaces oferecem organização e separação lógica, mas não garantem isolamento completo.

---
