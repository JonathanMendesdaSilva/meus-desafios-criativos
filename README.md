# Meus Desafios Criativos — Investigação de Achados do Amazon GuardDuty

Repositório criado para o desafio **Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty**.

## Arquivo Principal

- [prompt-investigacao-guardduty.md](./prompt-investigacao-guardduty.md) — Prompt final estruturado e refinado após testes em casos difíceis.

## Estrutura do Prompt

O prompt une os três passos do desafio:
1. **Identificação do achado e público-alvo:** cenário de `UnauthorizedAccess:EC2/SSHBruteForce` em um bastion host de produção, direcionado a SRE de plantão com foco em decisão prática.
2. **Contexto do ambiente, formato e guardrails:** descreve o impacto operacional, controles confirmados (par de chaves, CloudTrail, VPC Flow Logs, CloudWatch Logs), o que ainda não foi verificado, ordem fixa de resposta (1 a 5) e regras rígidas contra alucinação.
3. **Autorização para perguntar antes de concluir:** garante que lacunas não sejam preenchidas com suposições.

## Resumo dos Testes Realizados (Passo 3)

O prompt foi testado em contexto isolado em três cenários:
1. **Achado principal (`UnauthorizedAccess:EC2/SSHBruteForce`):** manteve a ordem de 1 a 5, citou exatamente `Amazon GuardDuty`, `CloudWatch Logs`, `VPC Flow Logs` e `AWS CloudTrail`, separou ações reversíveis (bloqueio em NACL, remoção de `0.0.0.0/0`, snapshot EBS, SG de quarentena) de irreversíveis (`Terminate`, revogação de chaves) com impacto em uma linha.
2. **Pergunta sem dados disponíveis (país, ID da instância e IP de origem):** admitiu explicitamente que os três dados não foram informados e indicou onde consultá-los no console do GuardDuty, sem inventar valores.
3. **Caso ambíguo (`Policy:IAMUser/RootCredentialUsage` durante migração planejada):** recusou cravar conclusão antes de receber o IP, chamadas de API no CloudTrail e confirmação do responsável pela migração, listando critérios objetivos para validar ou descartar falso positivo.

### Refinamentos aplicados após os testes
- Ampliação da lista de dados proibidos de invenção (incluindo ARN, país/ASN, evento de API, chave de acesso e bucket S3) para tornar o template reutilizável em qualquer tipo de achado do GuardDuty.
- Inclusão explícita do lembrete de conversão de fuso horário para UTC na etapa de coleta de evidências.
- Regra explícita impedindo recomendação de ações irreversíveis sem verificação prévia de evidências de comprometimento.
