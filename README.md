# GameStream — Arquitetura de Referência (Explicada para Times Técnicos)

Este documento detalha a arquitetura da GameStream, mantendo os termos técnicos essenciais e explicando-os de forma didática. O objetivo é responder às quatro perguntas do exercício: divisão da aplicação, resiliência, escalabilidade e segurança.

---

## 1. Divisão da Aplicação (Microsserviços e Desacoplamento)

A aplicação é dividida em **microsserviços**, que são componentes menores e independentes. Isso torna o sistema mais fácil de desenvolver, manter e escalar.

- **Microsserviço 1: Game Session Manager**

  - **Responsabilidade:** Gerencia tudo relacionado à sessão de jogo: cria a sessão, aloca recursos de hardware (GPU/CPU) e sincroniza o progresso.
  - **Justificativa:** Isolar esta função crítica significa que uma falha em uma única sessão de jogo não derruba o sistema inteiro para outros usuários.

- **Microsserviço 2: User Profile & Analytics Service**

  - **Responsabilidade:** Cuida dos dados do usuário (perfis, histórico, conquistas) e coleta dados de uso (telemetria).
  - **Justificativa:** Como esses dados não são essenciais para o streaming em tempo real, uma falha temporária aqui não interrompe as sessões de jogo ativas.

- **Mecanismo de Comunicação: Message Queue (Comunicação Assíncrona)**
  - **O que é?** É um sistema de "fila de mensagens" (como **AWS SQS**, **Google Pub/Sub** ou **Kafka**) que permite que os microsserviços conversem entre si de forma indireta (assíncrona).
  - **Por que usar?** Isso cria **desacoplamento**. Se um serviço estiver offline, as mensagens para ele se acumulam na fila e são processadas quando ele voltar. Isso evita gargalos e torna o sistema mais robusto.

---

## 2. Alta Resiliência e Disponibilidade (Distribuição Geográfica)

Para garantir que a plataforma esteja sempre online, usamos uma estratégia de distribuição global.

- **Conceito: Multi-Region com Multi-AZ (Active-Active)**

  - **O que é?** A aplicação é implantada em múltiplas **Regiões** geográficas (ex: EUA, Europa, Ásia). Dentro de cada Região, ela roda em múltiplas **Zonas de Disponibilidade (AZs)**, que são data centers fisicamente isolados. O modelo **Active-Active** significa que todas as regiões estão ativas e servindo usuários simultaneamente.
  - **Implementação:** Mínimo de 3 Regiões, cada uma com pelo menos 3 AZs.

- **Justificativa Técnica:**
  - **Baixa Latência:** O usuário é direcionado para a região mais próxima, otimizando o tempo de resposta (nosso alvo é <50 ms).
  - **Resiliência:** Falhas em um único AZ não afetam a região. Falhas em uma região inteira fazem com que o tráfego seja redirecionado para as outras, garantindo a continuidade do serviço.
  - **SLA Elevado:** Essa arquitetura nos permite oferecer um Acordo de Nível de Serviço (SLA) de alta disponibilidade, como 99.99%.

---

## 3. Escalabilidade de Tráfego (Entrada)

Para lidar com um grande volume de acessos, como o de 1 milhão de usuários, usamos uma porta de entrada inteligente.

- **Componente de Entrada: Global Load Balancer (GSLB) e API Gateway**

  - **O que fazem?** O **GSLB** (Balanceador de Carga Global) é o primeiro ponto de contato. Ele direciona o usuário para a região mais próxima e saudável. Em seguida, o **API Gateway** gerencia as requisições, aplicando regras de segurança e roteando para o microsserviço correto.
  - **Implementação:** Usa-se **Anycast/GSLB** para o roteamento global, combinado com um API Gateway que controla o acesso.

- **Como Evitamos Sobrecarga?**
  - **Health Checks:** O GSLB monitora a "saúde" das regiões para enviar tráfego apenas para onde tudo está funcionando.
  - **Rate Limiting:** O API Gateway limita o número de requisições por usuário para evitar abusos e ataques de negação de serviço.
  - **Auto-Scaling:** Grupos de servidores (ou contêineres com **Kubernetes HPA**) escalam horizontalmente, ou seja, o sistema adiciona ou remove máquinas automaticamente com base em métricas como uso de CPU, memória ou requisições por segundo.

---

## 4. Segurança por Design (Modelo Zero Trust)

Adotamos uma abordagem de **"Confiança Zero" (Zero Trust)**, onde nenhuma comunicação é confiável por padrão, mesmo dentro da nossa própria rede.

- **Pilar de Segurança: IAM, Service Mesh e mTLS**

  - **O que são?**
    - **IAM (Identity and Access Management):** Define papéis e permissões. Diz "quem" pode fazer "o quê".
    - **Service Mesh (ex: Istio, Linkerd):** Uma camada de rede que controla a comunicação entre microsserviços.
    - **mTLS (Mutual TLS):** O Service Mesh força que os dois serviços (o que envia e o que recebe a requisição) provem suas identidades um ao outro usando certificados digitais.

- **Por que é crucial?**
  - **Princípio do Menor Privilégio:** Cada serviço só tem permissão para acessar o que é estritamente necessário para sua função.
  - **Prevenção de Ataques:** O mTLS criptografa toda a comunicação interna, prevenindo ataques como _Man-in-the-Middle_.
  - **Redução do Risco:** Se um invasor comprometer um serviço, ele não conseguirá se mover lateralmente pela rede, pois cada nova comunicação exigirá autenticação.

---

## Notas Operacionais Rápidas

- **Observability:** Monitoramos tudo com métricas (**Prometheus**), rastreamento de requisições (**Jaeger**) e logs centralizados (**ELK/Opensearch**).
- **Backup e DR:** A estratégia Active-Active é a base, complementada por snapshots (cópias de segurança) e testes de failover.

---

**Resumo:** Esta arquitetura combina microsserviços desacoplados, distribuição geográfica e segurança Zero Trust para criar uma plataforma resiliente, escalável e segura, pronta para atender milhões de usuários.
