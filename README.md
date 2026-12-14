# Souzas Finance Bot

Bot de finanças pessoais no Telegram, rodando serverless na AWS. Registro de receitas e despesas por conversa guiada, com orçamentos, relatórios e exportação — construído como produto real, em piloto por convite, com dados financeiros de usuários reais. Por isso o código é privado e este repositório é a vitrine técnica do projeto.

**Status:** v1.10.1 em produção (piloto por convite) · 320 testes automatizados · 99,33% de cobertura

## O que o bot faz

- **Registro guiado** de receitas e despesas, com confirmação antes de gravar
- **Saldo inicial** e acompanhamento de saldo por período
- **Orçamentos** por categoria, com acompanhamento do consumido
- **Relatórios e resumos** do período direto na conversa
- **Exportação CSV** dos lançamentos, com proteção contra CSV injection
- **Cadastro por convite** de uso único, com expiração
- **Exclusão de conta e dados** pelo próprio usuário
- **Analytics opcional (opt-in)**, agregado e com k-anonimato — nenhum dado financeiro individual é exposto

## Arquitetura

```mermaid
flowchart LR
    U[Usuário no Telegram] -->|webhook HTTPS| F[Lambda Function URL]
    F --> L[AWS Lambda<br/>Python]
    L --> D[(DynamoDB<br/>single-table + PITR)]
    L --> S[SSM Parameter Store<br/>SecureString]
    L --> C[CloudWatch Logs<br/>+ alarmes]
    C --> N[SNS<br/>notificação de alarme]
    CT[CloudTrail] -.auditoria.-> L
```

- **Sem servidor para administrar:** webhook do Telegram chama a Function URL, a Lambda processa e responde. Custo proporcional ao uso para o volume do piloto.
- **DynamoDB single-table:** usuário, lançamentos, totais, orçamentos, convites e estado do fluxo guiado na mesma tabela, com isolamento por usuário na chave de partição e backup contínuo (PITR).
- **Segredos fora do código:** token do bot e segredo do webhook no SSM Parameter Store (SecureString).
- **Observabilidade:** logs no CloudWatch, alarmes com notificação via SNS e CloudTrail auditando a conta.
- **Infraestrutura como código em evolução:** template AWS SAM versionado no repositório privado (ambiente de staging); a produção ainda é operada com deploy manual autorizado e rollback documentado por release.

## Fluxo de uma mensagem

Toda requisição que chega no webhook passa por quatro validações antes de qualquer processamento:

1. **Método POST** — qualquer outro método é rejeitado.
2. **Secret token do webhook** comparado em tempo constante (`hmac.compare_digest`).
3. **JSON válido** — payload malformado não chega à lógica de negócio.
4. **Chat privado** — só processa se `chat_id == user_id`; o bot não opera em grupos.

Depois disso, o comando é roteado para a camada de serviços (contas, lançamentos, relatórios, analytics) e a escrita acontece via repositório DynamoDB.

## Decisões de segurança

| Risco | Decisão |
|---|---|
| Webhook forjado | Secret token validado em tempo constante antes do parse de negócio |
| Vazamento entre usuários | Isolamento por chave de partição; toda leitura/escrita é escopada ao usuário |
| Segredo no código | SSM SecureString; nenhum token ou credencial no repositório |
| Lançamento duplicado em reentrega do Telegram | Idempotência: a chave do lançamento deriva do `message_id` e a gravação usa condição de não-existência, em transação com a atualização dos totais |
| Concorrência (cliques repetidos, fluxos simultâneos) | Escritas condicionais, controle otimista de versão na reconstrução de totais e cooldown atômico na exportação |
| Convite reutilizado ou vazado | Token de convite de uso único, armazenado apenas como hash SHA-256, com expiração |
| CSV injection na exportação | Neutralização de células conforme recomendação OWASP |
| Erro interno vazando detalhe | Usuário só recebe mensagens de erro de entrada; logs registram apenas o tipo do erro, sem dados financeiros |
| Analytics identificando alguém | Opt-in, agregação com k-anonimato (grupos menores que 5 são suprimidos) |
| Direito de exclusão | Exclusão de conta e dados pelo próprio usuário, com aviso transparente sobre a retenção do backup (PITR) |

## Engenharia

- **Dinheiro sem float:** valores em centavos inteiros, parse com `Decimal`, formato brasileiro e teto de valor por lançamento.
- **Testes:** 320 testes (unitários e de integração com moto, exercitando transações e condições reais do DynamoDB), cobertura de 99,33% com mínimo de 90% travado na configuração do projeto.
- **Qualidade e supply chain:** ruff, cfn-lint, pip-audit, Dependabot, dependências pinadas (inclusive transitivas) e hook pre-push bloqueando push direto na `main`.
- **CI/CD:** GitHub Actions para testes e deploy da Lambda.
- **Ambiente de desenvolvimento:** Docker com imagem pinada por digest e usuário não-root; compose endurecido (sem rede, `cap_drop: ALL`, `no-new-privileges`) com credenciais fictícias de teste.
- **Documentação:** arquitetura, deploy, rollback e operação documentados no repositório privado; changelog por release com versão da Lambda e procedimento de rollback.

## Decisões e trade-offs

- **Single-table no DynamoDB** em vez de tabelas por entidade: os padrões de acesso são conhecidos e centrados no usuário, então uma tabela só reduz custo e simplifica transações. O preço é modelagem mais cuidadosa a cada funcionalidade nova.
- **Sem framework de bot:** o roteamento de comandos é próprio. Para um webhook serverless, isso evita dependência pesada e deixa o controle de validação e idempotência explícito no código.
- **Webhook em vez de polling:** a Lambda só executa quando há mensagem; nada fica rodando (e custando) ocioso.
- **Código privado durante o piloto:** o bot trata dados financeiros de pessoas reais. Esta vitrine pública mostra arquitetura, decisões e números do projeto.
- **IaC ainda não é a fonte da verdade:** o template SAM cobre staging e a produção é operada manualmente com rollback documentado. É a principal dívida técnica conhecida — fechar esse ciclo é o próximo passo de infraestrutura.

## Limitações conhecidas e próximos passos

- Publicar evidências visuais (prints/GIF com dados fictícios) e da CI/cobertura neste showcase.
- Subir o staging pelo SAM e aproximar o template da produção, reduzindo risco de drift.
- Tipagem gradual no código Python, com checagem na CI.
- Logs estruturados em JSON com correlação por atualização, substituindo os logs atuais.
- Quebrar o roteador de comandos em handlers menores, por comando.

## Sobre o desenvolvimento

Projeto desenvolvido por José Eduardo de Souza (Edu), desenvolvedor júnior em transição para a área de Cloud, com apoio de IA no desenvolvimento — as decisões de arquitetura, segurança e produto, e a revisão do código, são do autor.

- GitHub: [Souzas-Dev](https://github.com/Souzas-Dev)
- LinkedIn: [eduardosouza-dev](https://www.linkedin.com/in/eduardosouza-dev)
