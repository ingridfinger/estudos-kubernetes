# ☸️ Aula 10 — Ingress

> 🌷 Aprendendo a configurar o acesso externo às aplicações no Kubernetes utilizando Ingress e Traefik.

---

## 🩷 1. O que é Ingress?

O **Ingress** é um recurso do Kubernetes que permite definir regras de acesso HTTP e HTTPS às aplicações executadas dentro do cluster.

Com ele, podemos configurar regras para direcionar requisições com base em informações como:

- Nome do domínio (host);
- Caminho da URL (path);
- Serviço de destino;
- Configurações de HTTPS.

Dessa forma, diferentes aplicações podem ser acessadas por meio de um mesmo ponto de entrada, utilizando regras de roteamento.

## 🧩 2. Ingress x Ingress Controller

Embora estejam relacionados, Ingress e Ingress Controller são elementos diferentes.

### 🌐 Ingress

É o recurso do Kubernetes que contém as regras de roteamento. Ele define como as requisições devem ser direcionadas.

### ⚙️ Ingress Controller

É o componente responsável por observar os recursos Ingress e implementar as regras configuradas.

**Importante:** criar apenas um recurso Ingress não é suficiente para disponibilizar o roteamento. É necessário ter um Ingress Controller instalado e funcionando no cluster.

### 🔍 Como funciona?

O fluxo básico de uma requisição é:

**Cliente → Ingress Controller → Ingress → Service → Pod**

O Controller recebe a requisição, consulta as regras do Ingress e encaminha o tráfego para o Service correspondente, que direciona a comunicação aos Pods.

## 🐳 3. Conhecendo o Traefik

Existem diferentes opções de Ingress Controllers, como:

- Traefik;
- NGINX Ingress Controller;
- HAProxy Ingress;
- Kong Ingress Controller.

Nesta aula, utilizamos o **Traefik**, um proxy reverso e balanceador de carga que também pode atuar como Ingress Controller no Kubernetes.

Optamos por ele para realizar nossa prática de roteamento.

### 🌸 Por que utilizar o Helm?

Para instalar o Traefik, utilizamos o **Helm**, uma ferramenta que facilita a instalação e o gerenciamento de aplicações no Kubernetes.

O Helm utiliza Charts, que são pacotes contendo os recursos e as configurações necessários para instalar uma aplicação no cluster.

## 🖥️ 4. Preparando o ambiente

Antes de começar, verificamos os recursos disponíveis no cluster:

```powershell
kubectl get pods -A
```

Também verificamos se já existia alguma IngressClass:

```powershell
kubectl get ingressclass
```

Não havia Ingress Controller nem IngressClass instalados.

### Instalando o Helm

Como ainda não tínhamos o Helm instalado, utilizamos o Windows Package Manager:

```powershell
winget install Helm.Helm
```

Depois, verificamos a instalação:

```powershell
helm version
```

A versão instalada foi:

```text
v4.3.2
```

### Adicionando o repositório do Traefik

Adicionamos o repositório oficial dos Charts do Traefik:

```powershell
helm repo add traefik https://traefik.github.io/charts
```

Atualizamos os repositórios:

```powershell
helm repo update
```

Em seguida, pesquisamos os Charts disponíveis:

```powershell
helm search repo traefik/traefik
```

Utilizamos a versão `43.0.0` do Chart, correspondente à versão `3.8.0` do Traefik.

Antes de instalar, também verificamos os manifestos que seriam gerados:

```powershell
helm template traefik traefik/traefik --namespace traefik
```

Esse comando permite visualizar os recursos Kubernetes que seriam criados, sem instalá-los.

## ⚙️ 5. Instalando o Traefik

Com o repositório configurado, instalamos o Traefik:

```powershell
helm install traefik traefik/traefik `
  --namespace traefik `
  --create-namespace `
  --version 43.0.0
```

### 🔍 Entendendo o comando

| Parâmetro | Função |
| :--- | :--- |
| `helm install` | Instala um Chart no cluster. |
| `traefik` | Nome da instalação (release). |
| `traefik/traefik` | Chart utilizado. |
| `--namespace traefik` | Define o namespace da instalação. |
| `--create-namespace` | Cria o namespace caso ele não exista. |
| `--version 43.0.0` | Define a versão do Chart. |

A instalação foi concluída com sucesso:

```text
STATUS: deployed
REVISION: 1
```

### Verificando o Pod

```powershell
kubectl get pods -n traefik
```

O Pod do Traefik apareceu com o status `Running` e `1/1` container pronto.

### Verificando o Service

```powershell
kubectl get services -n traefik
```

O Service foi criado com o tipo `LoadBalancer`, disponibilizando as portas HTTP e HTTPS.

### Verificando a IngressClass

```powershell
kubectl get ingressclass
```

Encontramos a IngressClass:

```text
NAME      CONTROLLER
traefik   traefik.io/ingress-controller
```

Ela identifica o Controller responsável por processar os recursos Ingress associados a ela.

## 🌐 6. Criando nossa aplicação de teste

Para testar o roteamento, criamos uma aplicação utilizando Nginx.

### Criando o Deployment

```powershell
kubectl create deployment nginx-ingress --image=nginx:1.28 --replicas=2
```

O comando criou um Deployment com duas réplicas.

Verificamos os Pods:

```powershell
kubectl get pods
```

Os dois Pods ficaram em execução, cada um com seu próprio endereço IP.

### Criando o Service

Em seguida, criamos um Service do tipo ClusterIP:

```powershell
kubectl expose deployment nginx-ingress `
  --name=nginx-service `
  --port=80 `
  --target-port=80 `
  --type=ClusterIP
```

O Service recebeu o nome `nginx-service` e ficou responsável por direcionar as requisições para os Pods do Deployment.

### Verificando os Endpoints

Utilizamos:

```powershell
kubectl get endpoints nginx-service
```

O resultado apresentou os endereços IP dos dois Pods associados ao Service.

Também conhecemos o EndpointSlice, uma API mais atual para representar os destinos de um Service:

```powershell
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service
```

### Testando o Service

Antes de configurar o Ingress, verificamos se o Service conseguia acessar a aplicação.

Para isso, executamos um Pod temporário com BusyBox:

```powershell
kubectl run teste-nginx `
  --image=busybox:1.36 `
  --restart=Never `
  --rm -it `
  -- wget -qO- http://nginx-service
```

O comando retornou o HTML da página padrão do Nginx.

Isso confirmou que a comunicação interna entre os recursos estava funcionando.

## 🐳 7. Criando nosso recurso Ingress

Com o Traefik instalado e a aplicação funcionando, chegou a hora de configurar o roteamento.

Criamos uma pasta chamada `aula-10` para organizar os arquivos da prática.

Dentro dela, criamos o arquivo `ingress.yaml`:

```yaml
# API utilizada para criar um recurso Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
spec:
  # Define qual Ingress Controller será responsável
  ingressClassName: traefik
  rules:
    - host: nginx.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx-service
                port:
                  number: 80
```

### 🔍 Entendendo o arquivo

| Campo | Função |
| :--- | :--- |
| `apiVersion` | Define a versão da API utilizada. |
| `kind` | Identifica o tipo de recurso criado. |
| `metadata.name` | Define o nome do Ingress. |
| `ingressClassName` | Identifica o Ingress Controller responsável. |
| `rules` | Define as regras de roteamento. |
| `host` | Define o domínio utilizado na requisição. |
| `path` | Define o caminho da URL. |
| `pathType` | Define como o caminho será comparado. |
| `backend` | Define o destino da requisição. |
| `service.name` | Identifica o Service de destino. |
| `service.port.number` | Define a porta do Service. |

### 🌸 Entendendo o pathType

O Kubernetes oferece três opções principais:

- **Prefix:** corresponde a caminhos que começam com o valor configurado.
- **Exact:** corresponde exatamente ao caminho informado.
- **ImplementationSpecific:** deixa o comportamento depender da implementação do Controller.

Na nossa prática, utilizamos `Prefix` com o caminho `/`, permitindo o direcionamento das requisições para a raiz da aplicação.

### Aplicando o Ingress

Com o arquivo pronto, executamos:

```powershell
kubectl apply -f ingress.yaml
```

O recurso foi criado com sucesso:

```text
ingress.networking.k8s.io/nginx-ingress created
```

### Verificando o Ingress

```powershell
kubectl get ingress
```

O resultado apresentou o domínio `nginx.local`, a classe `traefik` e o endereço disponibilizado pelo Controller.

Para visualizar os detalhes:

```powershell
kubectl describe ingress nginx-ingress
```

Na saída, verificamos que a regra estava direcionando:

```text
Host: nginx.local
Path: /
Backend: nginx-service:80
```

Também foram apresentados os endereços dos dois Pods associados ao Service.

Isso confirmou que o Ingress reconheceu corretamente o Service e seus destinos.

## 💻 8. Acessando a aplicação pelo Windows

Após configurar o Ingress, tentamos acessar:

```text
http://nginx.local
```

Inicialmente, o navegador não conseguiu abrir a página.

Isso aconteceu porque o domínio `nginx.local` ainda não estava associado a um endereço IP no Windows.

Além disso, o endereço IP do LoadBalancer do Traefik pertencia à rede interna utilizada pelo Docker Desktop, não sendo diretamente acessível pelo navegador do Windows naquela configuração.

Para contornar essa situação, utilizamos duas configurações.

### 🌐 8.1. Criando um redirecionamento com port-forward

Executamos:

```powershell
kubectl port-forward -n traefik service/traefik 8080:80
```

O terminal apresentou:

```text
Forwarding from 127.0.0.1:8080 -> 8000
Forwarding from [::1]:8080 -> 8000
```

Esse comando criou um encaminhamento entre a porta `8080` do computador e a porta HTTP do Service Traefik.

**Observação:** o comando permanece em execução e mantém o terminal ocupado enquanto o encaminhamento estiver ativo. Isso é normal. Para encerrá-lo, basta pressionar `Ctrl + C`.

### 📝 8.2. Configurando o arquivo hosts

Mesmo com o port-forward funcionando, o navegador ainda não conseguia encontrar o domínio `nginx.local`.

Para resolver isso, editamos o arquivo `hosts` do Windows:

```text
C:\Windows\System32\drivers\etc\hosts
```

Adicionamos a seguinte linha:

```text
127.0.0.1 nginx.local
```

Essa configuração associa o domínio `nginx.local` ao endereço local do computador.

Como o arquivo `hosts` fica em uma pasta protegida do Windows, foi necessário abrir o Bloco de Notas como administrador para conseguir salvar a alteração.

Depois, atualizamos o cache DNS utilizando um PowerShell executado como administrador:

```powershell
ipconfig /flushdns
```

### ✨ 8.3. Testando no navegador

Com o port-forward ativo e o domínio configurado no arquivo `hosts`, acessamos:

```text
http://nginx.local:8080
```

A página padrão do Nginx foi exibida corretamente!

<details>
<summary>🌷 Entendendo o que aconteceu</summary>

1. O navegador solicitou a página utilizando o domínio `nginx.local`.
2. O Windows resolveu o domínio para `127.0.0.1`, por meio do arquivo `hosts`.
3. A requisição chegou à porta `8080` do computador.
4. O port-forward encaminhou a comunicação para o Service Traefik.
5. O Traefik identificou o domínio `nginx.local`.
6. O Ingress aplicou a regra configurada.
7. A requisição foi encaminhada para o Service `nginx-service`.
8. O Service direcionou a comunicação para um dos Pods Nginx.

</details>

**Resultado:** conseguimos acessar a aplicação utilizando o domínio configurado no Ingress, mesmo executando o Kubernetes localmente pelo Docker Desktop.

## 🔐 9. Conhecendo o HTTPS e o TLS

O Ingress também permite configurar o acesso seguro por HTTPS.

Para isso, podemos utilizar a configuração `tls`, informando:

- O domínio protegido;
- O Secret que contém o certificado TLS e sua chave privada.

Exemplo de estrutura:

```yaml
spec:
  tls:
    - hosts:
        - nginx.local
      secretName: meu-certificado
```

Nesse exemplo, `meu-certificado` representa um Secret que precisa existir no mesmo namespace do Ingress.

O Controller deve estar configurado para utilizar esse certificado.

Na nossa prática, trabalhamos apenas com HTTP. A configuração de HTTPS ficou como conteúdo teórico para estudos futuros.

## 🧹 10. Finalizando a prática

Depois de confirmar o funcionamento do Ingress, realizamos a limpeza dos recursos criados.

### Removendo o port-forward

Na janela em que o comando estava sendo executado, pressionamos:

```text
Ctrl + C
```

Isso encerrou o encaminhamento de portas.

### Removendo o Ingress

```powershell
kubectl delete ingress nginx-ingress
```

### Removendo o Service

```powershell
kubectl delete service nginx-service
```

### Removendo o Deployment

```powershell
kubectl delete deployment nginx-ingress
```

### Desinstalando o Traefik

Como instalamos o Traefik utilizando Helm, removemos a instalação com:

```powershell
helm uninstall traefik -n traefik
```

Depois, removemos o namespace:

```powershell
kubectl delete namespace traefik
```

### Conferindo a limpeza

Verificamos os Pods:

```powershell
kubectl get pods -A
```

Permaneceram apenas os componentes essenciais do cluster e o provisionador de armazenamento local.

Também verificamos:

```powershell
kubectl get ingressclass
```

O resultado foi:

```text
No resources found
```

E conferimos os Services:

```powershell
kubectl get services -A
```

Permaneceram apenas os Services essenciais do Kubernetes.

**Prática finalizada com sucesso!** 🎀

## 📝 11. Resumo da aula

- ☸️ Ingress é um recurso utilizado para definir regras de roteamento HTTP e HTTPS.
- ⚙️ Ingress Controller é o componente que implementa essas regras.
- 🐳 Traefik foi o Controller utilizado na prática.
- 📦 Helm facilitou a instalação e o gerenciamento do Traefik.
- 🧩 IngressClass identifica o Controller responsável.
- 🌐 `host` define o domínio utilizado no roteamento.
- 🔗 `path` define o caminho da URL.
- 📍 `backend` identifica o Service que receberá a requisição.
- 🔄 Services direcionam as requisições para os Pods.
- 🔐 TLS permite configurar conexões HTTPS.
- 💻 `kubectl port-forward` permitiu acessar o Traefik localmente.
- 📝 O arquivo `hosts` do Windows permitiu resolver o domínio `nginx.local`.
- 🧹 Ao final, removemos os recursos criados e desinstalamos o Traefik.

---
