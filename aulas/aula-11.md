# ☸️ Aula 11 — Comandos e Gerenciamento do Cluster

> 🌷 Revisando os principais comandos do kubectl para inspecionar, administrar e monitorar um cluster Kubernetes.

---

## 🩷 1. Introdução

O `kubectl` é a ferramenta de linha de comando utilizada para interagir com clusters Kubernetes.

Por meio dele, podemos consultar recursos, acompanhar aplicações, visualizar logs, executar comandos dentro de containers e administrar o estado do cluster.

Nesta aula, revisamos os principais comandos utilizados durante os estudos e realizamos uma prática de gerenciamento no cluster local do Docker Desktop.

## 🔍 2. Consultando informações do cluster

Começamos verificando o estado geral do ambiente.

### Listando os Nodes

```powershell
kubectl get nodes
```

Esse comando apresenta os Nodes disponíveis no cluster, seu estado, suas funções e a versão do Kubernetes.

Resultado:

```text
NAME                    STATUS   ROLES           VERSION
desktop-control-plane   Ready    control-plane   v1.36.1
```

O status `Ready` indica que o Node está disponível para executar suas funções no cluster.

### Listando os Pods de todos os Namespaces

```powershell
kubectl get pods -A
```

A opção `-A` permite visualizar os Pods de todos os Namespaces.

### Listando os Namespaces

```powershell
kubectl get namespaces
```

Também podemos utilizar a forma abreviada:

```powershell
kubectl get ns
```

### Listando os Services

```powershell
kubectl get services -A
```

Esse comando apresenta os Services existentes no cluster.

### Consultando o contexto atual

```powershell
kubectl config current-context
```

O contexto utilizado durante a prática foi:

```text
docker-desktop
```

## 🧩 3. Inspecionando os recursos

Além de listar os recursos, podemos consultar informações detalhadas sobre eles.

### Utilizando describe

```powershell
kubectl describe node desktop-control-plane
```

O comando apresenta informações detalhadas do Node, como:

- Estado e condições;
- Endereço IP;
- Capacidade de CPU e memória;
- Sistema operacional;
- Versão do Kubernetes;
- Container Runtime;
- Pods executados no Node;
- Recursos solicitados e limites configurados.

Entre as condições observadas, encontramos:

| Condição | Resultado | Significado |
| :--- | :--- | :--- |
| `MemoryPressure` | False | Não foi identificada pressão de memória. |
| `DiskPressure` | False | Não foi identificada pressão de disco. |
| `PIDPressure` | False | Não foi identificada pressão de processos. |
| `Ready` | True | O Node estava pronto para utilização. |

### Utilizando -o wide

```powershell
kubectl get pods -A -o wide
```

A opção `-o wide` apresenta informações adicionais, como o endereço IP dos Pods e o Node em que estão executando.

## 📋 4. Consultando eventos do cluster

Os eventos ajudam a acompanhar o que acontece durante o funcionamento do Kubernetes.

Para listar os eventos de todos os Namespaces em ordem cronológica:

```powershell
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Durante a prática, encontramos eventos como:

| Evento | Significado |
| :--- | :--- |
| `Scheduled` | O Pod foi associado a um Node. |
| `Pulling` | O Kubernetes iniciou o download de uma imagem. |
| `Pulled` | A imagem foi baixada. |
| `Created` | O container foi criado. |
| `Started` | O container foi iniciado. |
| `NodeReady` | O Node foi identificado como pronto. |

Também encontramos alguns eventos de alerta, como `FailedScheduling`, `FailedMount` e `Unhealthy`, relacionados ao processo inicial de inicialização do cluster.

Posteriormente, verificamos que os componentes estavam funcionando normalmente.

## 📜 5. Consultando logs

Os logs permitem visualizar as mensagens produzidas pelas aplicações e containers.

Para consultar os logs do Deployment CoreDNS:

```powershell
kubectl logs -n kube-system deployment/coredns
```

O CoreDNS é responsável pelo serviço de DNS interno do Kubernetes.

Durante a prática, observamos informações como:

```text
.:53
CoreDNS-1.14.2
linux/amd64
```

A indicação `.:53` mostra que o CoreDNS estava atendendo na porta 53.

Também utilizamos:

```powershell
kubectl logs pod-diagnostico
```

Esse comando permite consultar os logs de um Pod específico.

## 🖥️ 6. Executando comandos dentro de containers

O comando `kubectl exec` permite executar comandos dentro de um container de um Pod em execução.

Criamos um Pod de teste:

```powershell
kubectl run pod-diagnostico --image=nginx:1.28
```

Depois, verificamos sua versão do Nginx:

```powershell
kubectl exec pod-diagnostico -- nginx -v
```

Resultado:

```text
nginx version: nginx/1.28.3
```

Também acessamos o terminal do container:

```powershell
kubectl exec -it pod-diagnostico -- sh
```

Dentro do container, executamos:

```sh
pwd
ls /usr/share/nginx/html
```

O resultado foi:

```text
/
50x.html  index.html
```

Isso permitiu verificar o diretório atual e os arquivos existentes na pasta padrão de páginas do Nginx.

Para sair do terminal do container:

```sh
exit
```

## ⚙️ 7. Gerenciando Deployments

Durante a prática, revisamos a criação, o escalonamento e a remoção de Deployments.

### Criando um Deployment

```powershell
kubectl create deployment nginx-teste --image=nginx:1.28
```

O comando criou um Deployment chamado `nginx-teste`, utilizando a imagem `nginx:1.28`.

### Consultando os Deployments

```powershell
kubectl get deployments
```

### Alterando a quantidade de réplicas

```powershell
kubectl scale deployment nginx-teste --replicas=3
```

O comando alterou a quantidade desejada de réplicas de 1 para 3.

Em seguida, verificamos:

```powershell
kubectl get pods
```

O resultado apresentou três Pods em execução.

Isso reforçou o funcionamento do Deployment: ele gerencia um ReplicaSet, que mantém a quantidade desejada de Pods.

### Removendo o Deployment

```powershell
kubectl delete deployment nginx-teste
```

Ao remover o Deployment, o Kubernetes também removeu os Pods gerenciados por ele.

Confirmamos a remoção com:

```powershell
kubectl get deployments
kubectl get pods
```

Os dois comandos retornaram:

```text
No resources found in default namespace.
```

## 🔐 8. Gerenciando contextos e configurações

Um contexto define como o `kubectl` se conecta ao cluster, incluindo o cluster, as credenciais e, quando especificado, o Namespace padrão.

### Listando os contextos

```powershell
kubectl config get-contexts
```

Resultado:

```text
CURRENT   NAME             CLUSTER          AUTHINFO         NAMESPACE
*         docker-desktop   docker-desktop   docker-desktop
```

O asterisco indica o contexto atualmente selecionado.

### Consultando o contexto atual

```powershell
kubectl config current-context
```

Resultado:

```text
docker-desktop
```

### Visualizando a configuração atual

```powershell
kubectl config view --minify
```

Esse comando apresenta somente as informações relacionadas ao contexto atual, incluindo o endereço do servidor da API e os dados de autenticação.

**Atenção:** certificados, chaves privadas e outras informações de autenticação não devem ser compartilhados publicamente.

## 🎀 9. Criando aliases no PowerShell

Para agilizar a utilização do Kubernetes, podemos criar um alias para o comando `kubectl`.

Executamos:

```powershell
Set-Alias k kubectl
```

Depois, testamos:

```powershell
k get nodes
k get pods
```

Os comandos funcionaram normalmente.

O alias `k` permite executar os comandos do `kubectl` utilizando uma forma abreviada.

**Observação:** o alias criado dessa maneira é temporário e permanece disponível somente durante a sessão atual do PowerShell.

Para mantê-lo permanentemente, é necessário adicioná-lo ao perfil do PowerShell.

## 📊 10. Monitoramento de recursos

O Kubernetes oferece comandos para consultar o consumo de CPU e memória dos Nodes e Pods.

### Consultando o consumo dos Nodes

```powershell
kubectl top nodes
```

### Consultando o consumo dos Pods

```powershell
kubectl top pods -A
```

Durante a prática, ambos retornaram:

```text
error: Metrics API not available
```

Isso aconteceu porque a Metrics API não estava disponível no cluster.

O comando `kubectl top` depende do **Metrics Server**, componente responsável por coletar e disponibilizar métricas de utilização dos recursos.

Portanto, o erro não indicou uma falha geral do cluster, mas a ausência de uma API de métricas disponível naquele ambiente.

**Importante:** conhecer os comandos também envolve saber identificar suas dependências e interpretar mensagens de erro.

## 🧹 11. Finalizando a prática

Após os testes, removemos os recursos criados durante a aula:

```powershell
kubectl delete pod pod-diagnostico
kubectl delete deployment nginx-teste
```

Depois, verificamos o ambiente:

```powershell
kubectl get deployments
kubectl get pods
```

Os comandos confirmaram que os recursos de teste haviam sido removidos.

## 📝 12. Resumo da aula

- `kubectl get`: lista recursos do Kubernetes.
- `kubectl describe`: apresenta informações detalhadas de um recurso.
- `kubectl get -o wide`: exibe informações adicionais.
- `kubectl get events`: consulta eventos do cluster.
- `kubectl logs`: consulta logs de aplicações e containers.
- `kubectl exec`: executa comandos dentro de containers.
- `kubectl create`: cria recursos.
- `kubectl scale`: altera a quantidade desejada de réplicas.
- `kubectl delete`: remove recursos.
- `kubectl config`: consulta e administra configurações e contextos.
- `Set-Alias`: cria um comando abreviado no PowerShell.
- `kubectl top`: consulta métricas de consumo de CPU e memória, dependendo da disponibilidade da Metrics API.

---
