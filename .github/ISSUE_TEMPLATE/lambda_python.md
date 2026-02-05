---
name: "🚀 Nova Lambda (Python)"
about: Solicitação de criação de função Lambda via Terraform.
title: "[LAMBDA] "
labels: terraform, python, aws
---

## 🏗️ Terraform Specification: Lambda
**Módulo Base:** `modules/lambda`

### 🔧 Parâmetros
- **Nome:** - **Runtime:** Python 3.12
- **Memória:** 128MB
- **Timeout:** 30s

### 📧 Variáveis de Ambiente
```hcl
variables = {
  LOG_LEVEL = "INFO"
}