# Souzas Finance Bot — vitrine do projeto

Bot de finanças pessoais no Telegram, desenvolvido em Python com arquitetura serverless na AWS.

Este repositório é uma **vitrine técnica**. Ele explica a arquitetura, o fluxo de dados e as decisões de segurança do projeto. **O código-fonte fica em um repositório privado**, porque o bot está em piloto por convite e lida com dados financeiros de usuários.

> **Status:** em desenvolvimento · piloto por convite · iniciado em outubro de 2026
>
> Projeto individual da marca pessoal **Souzas Dev**, desenvolvido com apoio de IA no planejamento, no código e na documentação.

---

## O que o bot faz

- Registra receitas e despesas pelo Telegram, sempre com confirmação antes de gravar.
- Mostra saldo, extrato e resumo do período.
- Mantém os dados de cada usuário separados dos dados dos outros.

## Arquitetura

```mermaid
flowchart LR
    U["Usuário<br/>(conversa privada no Telegram)"] -->|mensagem| T["Telegram Bot API"]
    T -->|webhook HTTPS| L["AWS Lambda<br/>(Python)"]
    L --> V{"4 validações<br/>da requisição"}
    V -->|reprovada| X["Requisição descartada"]
    V -->|aprovada| D[("Amazon DynamoDB<br/>dados isolados por usuário")]
    S["SSM Parameter Store<br/>(segredos)"] -.->|lidos pela função| L
    L -.->|logs e métricas| C["Amazon CloudWatch<br/>(alarmes)"]
    L -->|resposta| T
```

| Serviço | Papel no projeto |
|---|---|
| **AWS Lambda** | Executa a lógica do bot em Python. Só roda quando chega uma mensagem, sem servidor ligado o tempo todo. |
| **Amazon DynamoDB** | Guarda lançamentos e totais. Cada registro pertence a um usuário, e as consultas são sempre feitas pelo usuário da conversa. |
| **SSM Parameter Store** | Guarda os segredos (token do bot e segredo do webhook) fora do código. |
| **AWS IAM** | Dá à função só as permissões que ela usa, na tabela que ela usa. |
| **Amazon CloudWatch** | Recebe logs e métricas da função e dispara alarmes. |

## O caminho de uma mensagem

1. O usuário envia uma mensagem ao bot em uma conversa privada.
2. O Telegram entrega a mensagem por **webhook** à função Lambda.
3. Antes de qualquer acesso aos dados, a requisição passa por **4 validações**:
   1. **Token secreto do webhook**: confirma que a chamada veio do Telegram.
   2. **Método HTTP**: só aceita o método esperado.
   3. **JSON válido**: descarta corpos malformados.
   4. **Conversa privada do próprio usuário**: ignora grupos e conversas de terceiros.
4. Se a mensagem for um lançamento, o bot pede **confirmação**. Nada é gravado sem ela.
5. Confirmado o lançamento, o registro e os totais acumulados são atualizados **em uma única transação** no DynamoDB, para que nunca fiquem diferentes entre si.

## Decisões de segurança

| Decisão | Por quê |
|---|---|
| Validar a requisição antes de tocar nos dados | Uma chamada falsa ou malformada é descartada sem acessar o banco. |
| Segredos no SSM Parameter Store | Nenhum token fica no código, no repositório ou em logs. |
| IAM com privilégio mínimo | Se a função for mal utilizada, o estrago fica limitado às ações e à tabela que ela realmente precisa. |
| Dados isolados por usuário | Um usuário nunca consulta ou altera lançamentos de outro. |
| Confirmação antes de gravar | Evita lançamentos acidentais. |
| Escrita transacional | Registro e totais são gravados juntos ou não são gravados. |
| Repositório do código privado | O bot está em piloto e trata dados financeiros pessoais. |

## Qualidade e operação

- **Testes automatizados** executados a cada alteração na **CI do GitHub Actions**.
- **Alarmes no Amazon CloudWatch** para monitorar a função.
- **Deploy por versões publicadas da função**, o que permite voltar a uma versão anterior (rollback).
- Fluxo de trabalho com Issues, branches e Pull Requests, e commits no padrão Conventional Commits.

## Tecnologias

Python · AWS Lambda · Amazon DynamoDB · AWS IAM · SSM Parameter Store · Amazon CloudWatch · Telegram Bot API · GitHub Actions

## Próximos passos

- Concluir a modularização do código.
- Ampliar o piloto por convite.
- Publicar aqui evidências da CI e do relatório de cobertura de testes.

---

**Eduardo Souza** · [Souzas Dev](https://github.com/Souzas-Dev) · [LinkedIn](https://www.linkedin.com/in/eduardosouza-dev/)

Souzas Dev | Build • Learn • Evolve
