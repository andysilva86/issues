#### Exemplo 2: `.github/ISSUE_TEMPLATE/infra_aws.md`
```markdown
---
name: "🏗️ Recurso de Infra (S3/SQS/SNS)"
about: Solicitação de recursos de infraestrutura via Terraform.
title: "[INFRA] "
labels: terraform, infrastructure
---

### 📦 Seleção de Recurso
- [ ] `aws_s3_bucket`
- [ ] `aws_sqs_queue`
- [ ] `aws_sns_topic`

**Configurações:**
(Descreva aqui os detalhes como nome do bucket, se é FIFO, etc)