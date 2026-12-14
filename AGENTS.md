# AGENTS.md: OrionPay Merchant Reconciliation

Instruções para qualquer agente de IA (Claude, GPT/Codex, Gemini e outros) e para pessoas novas no projeto. É a fonte única: `CLAUDE.md` só aponta para cá.

Reconcilia as parcelas de liquidação (`ops.settlement_entry`) em `PENDING`: faz a escrituração contábil e as passa para `SCHEDULED`. Dois gatilhos: a fila `liquidation.queue` (RabbitMQ, em tempo real) e o job Spring Batch `settlementReconcilerJob` (a cada minuto, para as que ficaram para trás). Spring Boot 3.3, PostgreSQL, RabbitMQ. Porta 8086 no profile `local`.

- **Saques presos não são daqui**: pelo ADR 0002 do merchant-service, quem resolve é o `orionpay-merchant-payout`. Este serviço deixou de fazer isso; não traga de volta.
- O `README_reconciliation.md` pode estar atrás do código; na dúvida, valem o código e as regras compartilhadas abaixo.

## Build e testes

- **JDK**: o `pom.xml` não fixa `java.version`, então vale o padrão do Spring Boot 3.3 (Java 17). Compile com JDK 21, como os outros serviços (`JAVA_HOME`); com JDK mais novo o Lombok quebra.
- Testes: `./mvnw test`, com **Docker ativo** (Testcontainers).

## Como entregar uma mudança

Mesmo fluxo do merchant-service: teste vermelho primeiro, uma branch por correção a partir de `develop`, commits em português (`tipo(escopo): descrição (IDs)`), PR para `develop` com Summary, Evidence e Merge Danger, merge commit e a branch fica.

<!-- regras-compartilhadas:inicio. Gerado a partir de orionpay-merchant-service/docs/agents/regras-compartilhadas.md por tools/agents/sync_regras_compartilhadas.py; não edite aqui. -->
## Regras compartilhadas (fonte: orionpay-merchant-service)

As regras de dinheiro, do razão e do schema valem para todos os serviços e ficam num lugar só, o repositório
`orionpay-merchant-service`. **Não copie o texto delas para cá: aponte.** Uma cópia envelhece sem ninguém perceber.
Na máquina, os repositórios são irmãos (`../orionpay-merchant-service/`); fora dela, use os links do GitHub.

- **Fluxo que move dinheiro** (autorização, saque, antecipação, liquidação, estorno, saldo, razão): skill
  `orionpay-specialist`, em [GitHub](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/.claude/skills/orionpay-specialist/SKILL.md)
  ou `../orionpay-merchant-service/.claude/skills/orionpay-specialist/SKILL.md`.
- **Testes** (criar, corrigir, provar um bug): skill `orionpay-tester`, em
  [GitHub](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/.claude/skills/orionpay-tester/SKILL.md)
  ou `../orionpay-merchant-service/.claude/skills/orionpay-tester/SKILL.md`.
- **Decisões de modelo** ([`docs/adr/`](https://github.com/franciscoaraujo/orionpay-merchant-service/tree/main/docs/adr)):
  - 0001: o saldo do lojista é só dinheiro liberado.
  - 0002: dinheiro só sai pelo saque; os saques presos por timeout são do `orionpay-merchant-payout`.
  - 0003: todo journal novo é partida dobrada (contrapartida numa conta da casa).
  - 0004: a parcela só é liberada depois que a bandeira liquida a venda e a conciliação casa.
- **Schema** (`core`, `ops`, `accounting`, `audit`): é do merchant-service, versionado com Flyway em
  `src/main/resources/db/migration`. Mudança nesses schemas é uma migration nova num PR de lá; os outros serviços só leem e gravam neles (schema próprio de um
  serviço, como o `visa_interchange`, fica no repositório dele).
- **Ordem de deploy e backlog transversal** (`DB-*`, `FIN-*`, `SEC-*`): seção "Banco de dados" do
  [`AGENTS.md`](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/AGENTS.md) e
  [`docs/BACKLOG.md`](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/docs/BACKLOG.md) do merchant-service.
- **Mudou uma regra destas?** O PR é no merchant-service; depois, `python -I tools/agents/sync_regras_compartilhadas.py`
  de lá atualiza este bloco em todos os serviços.
<!-- regras-compartilhadas:fim -->
