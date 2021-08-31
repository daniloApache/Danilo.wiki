# O que é gerenciamento de containers?
Quando você faz a utilização de containers é preciso organizar, gerenciar e monitorar os containers em execução. Todo esse gerenciamento se chama orquestração. Existem ferramentas de orquestração que fazem o gerenciamento de múltiplos containers. Os mais conhecidos são o OpenShift e o Kubernetes.

## Kubernetes
Kubernetes é um plataforma de código aberto, portável e extensiva para o gerenciamento de cargas de trabalho e serviços distribuídos em contêineres, que facilita tanto a configuração declarativa quanto a automação. Ele possui um ecossistema grande, e de rápido crescimento. Serviços, suporte, e ferramentas para Kubernetes estão amplamente disponíveis.
* [Documentação oficial kubernetes](https://kubernetes.io/pt-br/docs/home/)
## OpenShift
O OpenShift é uma plataforma de código aberto desenvolvida pela Red Hat que auxilia no processo de orquestração de containers baseada em Kubernetes e containers Linux de maneira independente da plataforma na qual os containers serão executados.
* [Documentação oficial openshift](https://docs.openshift.com/)

***

# Primeiros passos
## Conhecendo o Kubernetes
* Para que serve o Kubernetes?
* Como o Kubernetes funciona?
* Quais são os principais componentes da ferramenta?
* O que é, e para o que serve a API?
* O que é, e para o que serve o kubectl?
## Criando um cluster
* Como iniciar um cluster?
* Como fazer a instalação manual do kubectl?
## Criando e entendendo os pods
* O que é e para que serve um Pod?
* Como utilizar o kubectl para criar um Pod?
* Como criar um pod de maneira imperativa?
* As desvantagens de criar recursos de maneira imperativa
* As vantagens de criar recursos de maneira declarativa
* Como funcionam as diferentes versões da API?
## Expondo pods com services
* O que são e para que servem os Services
* Como garantir estabilidade de IP e DNS
* Como criar um Service
* Labels são responsáveis por definir a relação Service x Pod
* Um ClusterIP funciona apenas dentro do cluster
* Um NodePort expõe Pods para dentro e fora do cluster
* Um LoadBalancer também é um NodePort e ClusterIP
* Um LoadBalancer é capaz de automaticamente utilizar um balanceador de carga de um cloud provider
## Aplicando services ao projeto

