# LIFE QUEST — ADR-001: Modelo de Progressão Híbrida

- **ID:** ADR-001
- **Data:** 21/12/2026
- **Status:** Aprovada pelo Product Owner
- **Responsável pela decisão:** Xavi (Product Owner)
- **Domínio:** Gamification
- **Contexto:** LIFE QUEST — MVP multicontexto (Solo, Casais, Social e Família)

## 1. Contexto

O LIFE QUEST atenderá experiências individuais e coletivas por meio de espaços independentes. O produto precisa reconhecer a trajetória geral de cada pessoa sem apagar a evolução específica construída em cada espaço.

Foram considerados três modelos: progressão exclusivamente global, exclusivamente por espaço e híbrida.

## 2. Decisão

Adotar o **modelo híbrido**, composto por:

1. **Progressão global do jogador:** consolida a evolução geral da pessoa na plataforma.
2. **Progressão contextual por espaço:** registra a evolução daquela pessoa dentro de cada espaço do qual participa.

A escolha foi explicitamente aprovada pelo Product Owner em 21/12/2026.

## 3. Regras de domínio propostas

- Cada jogador possui uma identidade global única.
- Cada espaço mantém uma progressão contextual independente por participante.
- Uma conclusão aprovada pode originar lançamentos de XP global e contextual, conforme política de pontuação configurada.
- Cada lançamento de XP deve identificar origem, jogador, espaço quando aplicável, evento causador, regra aplicada, quantidade, data e referência de idempotência.
- A mesma conclusão não pode gerar lançamentos duplicados no mesmo escopo.
- XP não pode ser concedido diretamente pelo frontend; somente o domínio Gamification, após evento autorizado e validação das regras.
- Estornos, ajustes administrativos e correções devem gerar lançamentos compensatórios auditáveis, sem apagar o histórico original.
- O XP contextual pertence ao contexto do espaço e não deve ser transferido entre espaços.
- A saída de um espaço não deve apagar o histórico contextual; retenção, anonimização e exclusão seguem política de privacidade e LGPD.
- Conquistas podem ser globais ou contextuais, com escopo explícito.

## 4. Impactos no domínio Gamification

### Conceitos e agregados

- `PlayerProgress`: XP e nível global do jogador.
- `SpaceMemberProgress`: XP e nível do participante em um espaço.
- `ExperienceTransaction`: lançamento imutável de XP, com escopo global ou contextual.
- `AchievementDefinition` e `PlayerAchievement`: conquistas com escopo global ou de espaço.
- `ProgressionPolicy`: regras e versões das fórmulas de XP e níveis.

Os nomes são propostas conceituais e deverão ser validados na modelagem tática e no ADR de arquitetura.

### Invariantes

- Saldo de XP deve ser reconciliável pela soma dos lançamentos válidos.
- A concessão é atômica: lançamento, atualização de saldo/projeção e registro de idempotência devem preservar consistência transacional.
- O evento de conclusão aprovado deve ter identificador único e origem verificável.
- A política de XP aplicada deve ser registrada para permitir auditoria após mudanças futuras de balanceamento.
- Consultas de progresso devem respeitar o isolamento e as permissões do espaço.

## 5. Questões em aberto — não decididas por este ADR

- Se toda missão concede XP global e contextual simultaneamente ou se haverá pesos/regras diferentes.
- Fórmula de níveis, curva de XP, limites e progressão máxima.
- Se haverá XP coletivo separado do XP individual.
- Como serão tratados participantes menores de idade e controles parentais nos espaços Família.
- Política de temporadas, reinicializações ou ciclos de progressão.
- Regras de migração e compensação caso a política de XP mude.

Esses pontos exigem propostas específicas e aprovação do Product Owner antes da implementação.

## 6. Alternativas consideradas

- **Somente global:** simples, mas reduz a identidade e autonomia dos espaços.
- **Somente por espaço:** oferece independência, mas fragmenta a trajetória geral do jogador.
- **Híbrida (escolhida):** combina continuidade pessoal e progresso contextual, com maior complexidade de domínio e auditoria.

## 7. Consequências

### Positivas

- A pessoa mantém uma trajetória contínua na plataforma.
- Cada espaço pode construir sua própria experiência e ritmo.
- O produto atende Solo, Casais, Social e Família sem contas separadas.
- Conquistas e relatórios podem ter escopo global ou contextual.

### Custos e riscos

- Maior complexidade de modelagem, consistência e relatórios.
- Necessidade de idempotência por escopo e rastreabilidade de eventos.
- Necessidade de definir claramente regras de XP para evitar inflação e exploração entre espaços.

## 8. Critérios de aceite para a implementação

1. Um jogador possui exatamente um registro de progressão global.
2. Um jogador pode possuir um registro contextual por espaço em que participa.
3. A conclusão aprovada gera lançamentos de XP conforme política aprovada.
4. Reenvio do mesmo evento não duplica XP global nem contextual.
5. O histórico permite identificar a origem e a regra de cada lançamento.
6. Consultas de um espaço não expõem dados de progresso de espaços não autorizados.
7. Testes cobrem concorrência, idempotência, autorização, estornos e reconciliação.

## 9. Referências

- LIFE QUEST — PRD v1.0, especialmente requisitos RF-011, RF-012, RF-013 e regras RN-001, RN-004, RN-005 e RN-006.
- LIFE QUEST — Protocolo de Execução com Agentes de IA v1.0.

---

**Decisão registrada:** modelo de progressão híbrida aprovado pelo Product Owner. A aprovação desta ADR não aprova automaticamente as questões em aberto nem autoriza implementação sem critérios e backlog validados.
