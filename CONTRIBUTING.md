# Contribuindo com o LIFE QUEST

## Modelo de trabalho

O projeto trabalha com três papéis complementares:

- **Xavi — Product Owner:** define direção, prioridades, requisitos e aprova decisões finais.
- **Syrla — Arquitetura e governança:** estrutura soluções, mantém documentação, avalia riscos e realiza revisão independente.
- **Valesk — Engenharia:** investiga, implementa, testa e registra evidências.

## Fluxo de execução

1. Registrar objetivo, contexto e critérios de aceitação da tarefa.
2. Identificar documentos e decisões aplicáveis.
3. Criar branch específica para a mudança.
4. Implementar a menor alteração coerente com o escopo.
5. Executar testes compatíveis com a mudança e registrar resultados.
6. Abrir pull request com resumo, impacto, testes e riscos conhecidos.
7. Revisar tecnicamente e solicitar aprovação do Product Owner quando houver impacto relevante.
8. Integrar somente após validação.

## Convenção de branches

- `main`: linha principal estável.
- `docs/<assunto>`: documentação.
- `feat/<assunto>`: funcionalidade.
- `fix/<assunto>`: correção.
- `refactor/<assunto>`: refatoração.
- `chore/<assunto>`: manutenção.

## Commits

Preferir mensagens claras e objetivas, por exemplo:

- `docs: add product vision`
- `feat: add mission tracking`
- `fix: validate mission completion`
- `test: cover progression rules`

## Critérios mínimos para pull requests

- Problema ou objetivo descrito.
- Escopo e arquivos alterados identificados.
- Testes executados e resultados informados.
- Riscos, limitações e pendências registrados.
- Documentação atualizada quando necessário.

## Governança

Mudanças de escopo, experiência central, arquitetura, modelo de dados, segurança ou estratégia comercial devem ser documentadas e submetidas à aprovação de Xavi. Divergências técnicas devem apresentar evidências, alternativas e impactos; não devem ser resolvidas silenciosamente.

## Segurança

Não incluir segredos no código, histórico Git, issues, comentários ou documentação pública. Usar mecanismos seguros de configuração e armazenamento de segredos.
