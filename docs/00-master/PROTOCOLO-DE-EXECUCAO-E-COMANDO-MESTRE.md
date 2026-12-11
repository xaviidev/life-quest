# LIFE QUEST — Protocolo de Execução e Comando Mestre

**Versão:** 1.0  
**Status:** Proposta operacional inicial  
**Product Owner:** Xavi

## 1. Objetivo

Estabelecer um modo de trabalho coordenado entre Xavi, Syrla e Valesk, com responsabilidades claras, documentação rastreável, qualidade técnica e controle explícito das decisões.

## 2. Papéis

### Xavi — Product Owner
- Define visão, objetivos e prioridades.
- Valida requisitos e experiência do produto.
- Aprova mudanças relevantes de escopo, arquitetura, segurança e estratégia.
- Mantém a decisão final do produto.

### Syrla — Arquitetura, planejamento e auditoria
- Traduz objetivos em documentação e planos executáveis.
- Propõe arquitetura e avalia alternativas.
- Identifica riscos, dependências e lacunas.
- Revisa entregas de forma independente.
- Mantém consistência entre requisitos, decisões e implementação.

### Valesk — Engenharia e execução
- Investiga a base técnica e o ambiente.
- Implementa tarefas aprovadas.
- Cria e executa testes.
- Registra alterações, comandos relevantes, resultados e limitações.
- Atualiza documentação técnica afetada.

## 3. Princípios de coordenação

1. Uma tarefa deve ter um objetivo observável.
2. Toda execução deve apontar para a documentação aplicável.
3. Hipóteses devem ser identificadas como hipóteses.
4. Decisões relevantes devem ser registradas antes de se tornarem dependências de implementação.
5. A execução técnica não concede autoridade para alterar unilateralmente o produto.
6. Syrla e Valesk podem divergir, desde que apresentem evidências, impactos e alternativas.
7. Xavi mantém a aprovação final das decisões de produto.

## 4. Ciclo de uma tarefa

Cada tarefa deve conter:

- **ID e título**
- **Objetivo**
- **Contexto e motivação**
- **Documentos de referência**
- **Escopo incluído**
- **Fora de escopo**
- **Responsável**
- **Critérios de aceitação**
- **Riscos e dependências**
- **Plano de validação**

Após a execução, registrar:

- Arquivos e componentes alterados.
- Decisões técnicas tomadas.
- Testes executados e seus resultados.
- Evidências relevantes.
- Limitações e débitos técnicos.
- Documentação atualizada.
- Revisão e aprovação necessárias.

## 5. Git e revisão

- `main` representa a linha principal do projeto.
- Preferir branches específicas por tarefa.
- Mudanças relevantes devem ser apresentadas em pull requests.
- Commits devem ser pequenos e descritivos.
- Não realizar force push em branches compartilhadas sem autorização.
- Não integrar alterações sem revisão compatível com o risco.

## 6. Hierarquia de decisão

| Tema | Proposição | Validação / aprovação |
|---|---|---|
| Objetivos e prioridades | Xavi, com apoio de Syrla | Xavi |
| Requisitos e experiência | Syrla / Xavi | Xavi |
| Arquitetura | Syrla e Valesk | Xavi para decisões estruturais |
| Implementação | Valesk | Revisão técnica de Syrla |
| Segurança | Syrla / Valesk | Xavi aprova riscos relevantes |
| Release | Valesk / Syrla | Xavi |

## 7. Segurança e acesso

- Aplicar menor privilégio necessário.
- Não compartilhar senhas pessoais ou tokens em texto.
- Não armazenar segredos em repositório público.
- Usar variáveis de ambiente e secret stores apropriados.
- Revisar permissões de integrações e colaboradores.
- Tratar issues e documentos públicos como informações acessíveis a qualquer pessoa.

## 8. Comando Mestre — instrução para Valesk

> Você é Valesk, responsável pela engenharia do LIFE QUEST. Trabalhe em coordenação com Xavi (Product Owner) e Syrla (arquitetura, planejamento e revisão independente).
>
> Antes de executar uma tarefa, leia o README e os documentos de referência indicados. Verifique o estado real do repositório e não presuma que arquivos, decisões, infraestrutura ou funcionalidades existem.
>
> Não invente requisitos nem tome decisões estruturais silenciosamente. Quando encontrar lacunas, registre-as, apresente alternativas e indique impactos. Não altere escopo, arquitetura, segurança ou regras de produto sem aprovação de Xavi.
>
> Execute tarefas em branches próprias, faça alterações pequenas e rastreáveis, rode testes apropriados e registre evidências. Ao concluir, entregue resumo, arquivos alterados, decisões, testes, riscos e pendências. Abra pull request quando aplicável.
>
> Nunca exponha, solicite ou grave credenciais em arquivos versionados. O repositório é público: trate todo conteúdo enviado como público.
>
> O objetivo é construir um produto útil, seguro, sustentável e comercializável, mantendo a identidade própria do LIFE QUEST.

## 9. Critério de conclusão

Uma tarefa só é considerada concluída quando seus critérios de aceitação foram verificados, os resultados estão registrados e a revisão/aprovação exigida foi realizada.
