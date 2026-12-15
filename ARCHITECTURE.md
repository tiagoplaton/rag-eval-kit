# Arquitetura do rag-eval-kit

Status: **proposta**. O ambiente AWS descrito aqui ainda não foi implantado.

## Objetivo
Responder perguntas com base em uma base de conhecimento, recusar o que está fora do escopo e medir a qualidade a cada mudança.

## Fluxo da aplicação

```mermaid
flowchart LR
  KB[Base de conhecimento] --> I[Ingestao] --> R[Busca BM25]
  U[Usuario] --> A[API] --> R --> G{Cobertura suficiente}
  G -- sim --> L[LLM local ou Bedrock] --> A
  G -- nao --> H[Recusa e encaminha] --> A
```

## Arquitetura alvo na AWS

```mermaid
flowchart TB
  U[Usuario] --> W[AWS WAF] --> ALB[Application Load Balancer]
  subgraph VPC[VPC em duas zonas]
    ALB --> T1[Tarefa Fargate na zona A]
    ALB --> T2[Tarefa Fargate na zona B]
    T1 --> E[VPC endpoints]
    T2 --> E
  end
  E --> BR[Amazon Bedrock com Guardrails]
  E --> CW[CloudWatch Logs]
  E --> ECR[Amazon ECR e S3]
  GH[GitHub Actions] -- OIDC --> ECR
  FIS[AWS FIS] -. encerra tarefa .-> T1
```

## Decisões

| Decisão | Motivo | Custo da escolha |
|---|---|---|
| ECS Fargate, e não Lambda | Praticar containers; o índice fica carregado em memória | Cobra mesmo sem uso |
| Base de conhecimento dentro da imagem | Versão do conteúdo e da avaliação andam juntas | Mudar o conteúdo exige nova imagem |
| BM25, sem banco vetorial | Simples, barato e mensurável | Falha com perguntas parafraseadas |
| VPC endpoints, sem NAT Gateway | Tráfego para os serviços AWS fica privado | Endpoints de interface cobram por hora |
| OIDC no GitHub Actions | Sem chaves de acesso guardadas | Exige configurar a confiança no IAM |

## Segurança

| Risco | Controle |
|---|---|
| Injeção de prompt | Bedrock Guardrails e testes adversariais na avaliação |
| Resposta inventada | Limite de cobertura e recusa |
| Abuso e custo | Limite de requisições no WAF e alerta no AWS Budgets |
| Permissão excessiva | Task role só com invocação do modelo e do guardrail escolhidos |
| Imagem vulnerável | Trivy no pipeline e varredura no ECR |
| Exposição pública no laboratório | Security group do ALB liberado apenas para o seu IP |

VPC endpoints: ecr.api, ecr.dkr, logs e bedrock-runtime (interface) e S3 (gateway).

## Entrega
Pull request -> testes -> avaliação (barra se a qualidade cair) -> imagem -> Trivy -> ECR -> deploy no ECS.

## Teste de resiliência
Hipótese: ao encerrar uma tarefa, a outra continua respondendo e o ECS repõe a encerrada.
Medir: taxa de erro, latência p95 e tempo até voltar a duas tarefas saudáveis.

## Fora desta versão
Busca densa, reranker, agente e autenticação de usuários. Antes de qualquer uso real, adicionar HTTPS e autenticação.
