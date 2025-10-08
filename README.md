# GameStream — Arquitetura de Referência (Respostas orientadas às 4 perguntas)

Este documento reordena a arquitetura proposta para responder diretamente às quatro perguntas do exercício: divisão da aplicação, resiliência geográfica, escalabilidade de entrada e segurança por design.

---

## 1. Divisão da Aplicação (Microsserviços e Desacoplamento)

- Microsserviço 1 (Função Crítica): **Game Session Manager**

  - Responsabilidade: criação, gerenciamento e manutenção de sessões de streaming; alocação de GPU/CPU; estado de sessão, save states e sincronização de progresso.
  - Justificativa: falhas aqui impactam apenas sessões específicas; isolamento garante que o serviço de streaming principal continue operando para outras sessões.

- Microsserviço 2 (Função Crítica): **User Profile & Analytics Service**

  - Responsabilidade: armazenamento de perfis, preferências, histórico, conquistas e coleta de telemetria/analytics.
  - Justificativa: dados não críticos ao streaming em tempo real; queda temporária não interrompe sessões ativas.

- Mecanismo de Comunicação (conceito de Cloud): **Message Queue / Service Bus (assíncrono)**
  - Ex.: AWS SNS/SQS, Google Pub/Sub, Azure Service Bus ou Kafka.
  - Por que usar: desacoplamento assíncrono garante que, se um microsserviço falhar, eventos ficam enfileirados e são processados quando o serviço retornar; reduz latência da cadeia crítica de streaming.

---

## 2. Alta Resiliência e Disponibilidade (Geografia)

- Conceito de Distribuição: **Multi-Region com Multi-AZ (Active‑Active)**

  - Deploy mínimo em 3 regiões geográficas (ex.: US-East, EU-West, APAC), cada região com ≥3 AZs.
  - Active-Active para tráfego e replicação de dados críticos com replicação assíncrona/multi‑master controlada.

- Justificativa:
  - Latência reduzida (usuário conecta à região mais próxima → objetivo <50 ms).
  - Resiliência a falhas regionais e isolamento de falhas por AZ.
  - Continuidade de serviço e compliance de residência de dados.
  - Suporte a SLA alto (ex.: 99.99%).

---

## 3. Escalabilidade de Tráfego (Entrada)

- Serviço necessário (primeiro componente a receber requisições): **Global Load Balancer / API Gateway (GSLB + Edge)**

  - Função: receber todas as requisições de usuários, fazer roteamento por latência/saúde para a região correta, aplicar WAF, rate limiting, TLS termination e autenticação inicial.
  - Implementação típica: Anycast/GSLB + API Gateway integrado (ex.: Cloud CDN/GSLB com ALB/NLB regionais e API Gateway).

- Como garante que nenhum servidor fique sobrecarregado:
  - Health checks constantes e weighted routing para regiões saudáveis.
  - Rate limiting por IP/cliente e quotas no API Gateway.
  - Regional ALB/NLB distribui entre AZs; atrás dele Auto-scaling Groups ou K8s HPA escalam horizontalmente conforme CPU, memória, requests/s ou métricas customizadas (p.ex. sessions active).
  - Connection draining e circuit breakers para remover instâncias sem derrubar sessões ativas; sticky sessions somente se necessário (preferir state store externo).

---

## 4. Segurança por Design (Identity and Access)

- Pilar de Segurança (Conceito): **Identity and Access Management + mTLS via Service Mesh (Zero Trust)**

  - Componentes: API Gateway (authn/authz com OAuth2/JWT), Service Mesh (mTLS para service-to-service), IAM roles/policies e gerenciamento de segredos (Vault/KMS).

- Por que é crucial:
  - Garante que somente o Microsserviço 1 autenticado e autorizado acesse o Microsserviço 2 (princípio do least privilege).
  - mTLS e tokens curtos evitam spoofing e Man‑in‑the‑Middle; logs e auditoria permitem forensics.
  - Arquitetura Zero Trust reduz risco de movimento lateral em caso de comprometimento.

---

## Notas Operacionais Rápidas

- Observability: métricas (Prometheus), tracing (Jaeger), logs centralizados (ELK/Opensearch).
- Backup e DR: Active‑Active + snapshots e testes de failover periódicos.
- Tecnologias sugeridas: AWS/GCP/Azure, Redis/CockroachDB/DynamoDB, Kafka/SNS+SQS, Istio/Linkerd, Prometheus/Grafana.

---

Resumo: cada resposta está alinhada para garantir que a aplicação seja desacoplada, geograficamente resiliente, capaz de escalar ao pico de 1 milhão de usuários e segura por design, atendendo aos requisitos do exercício.
