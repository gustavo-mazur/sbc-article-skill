# SBC Article: skill para artigos no padrão SBC

> Skill para agentes de código (Claude Code) que ajuda o pesquisador a estruturar, escrever, formatar em LaTeX e validar artigos acadêmicos no padrão da Sociedade Brasileira de Computação.

![Licença MIT](https://img.shields.io/github/license/gustavo-mazur/sbc-article-skill?style=flat-square)
![Estrelas](https://img.shields.io/github/stars/gustavo-mazur/sbc-article-skill?style=flat-square)

> **Aviso de integridade acadêmica.** A skill é um copiloto normativo e consultor de estrutura. **Não deve gerar artigos inteiros de forma autônoma.** Ela ajuda a organizar suas ideias e dados reais no fluxo IMRaD, conferir normas da SBC e do LaTeX, revisar a fluidez de texto escrito por você e achar lacunas de argumentação. Autoria, veracidade dos dados e conclusões são responsabilidade do pesquisador. Nunca submeta texto gerado por IA sem revisão humana completa, e verifique cada referência: a skill manda o agente não inventar citações, mas a conferência final é sua.

## O que ela faz

Ao ser ativada, a skill pergunta o que você quer fazer e segue o workflow correspondente:

| Workflow | Para quê |
|---|---|
| `kickoff-article` | Iniciar um artigo a partir de uma ideia ou pesquisa |
| `organize-data` | Estruturar dados e resultados que você já tem |
| `write-section` | Escrever ou melhorar uma seção (introdução, metodologia, conclusão, resumo) |
| `find-evidence` | Buscar embasamento científico e referências |
| `latex-formatting` | Formatar no template LaTeX da SBC |
| `validate-article` | Validar com a lista de Definition of Done (DoD) e a rubrica de qualidade |
| `select-venue` | Escolher evento ou revista (com o guia de Qualis atualizado para 2025-2028) |
| `check-citations` | Verificar se uma referência existe e checar seu Qualis |

O artigo só é considerado pronto para revisão final com 100% dos itens bloqueantes do [`templates/dod-checklist.md`](templates/dod-checklist.md) e pelo menos 24 de 30 na [rubrica de qualidade](templates/quality-rubric.md).

## Instalação

Clone o repositório dentro da pasta de skills do Claude Code (`~/.claude/skills/` no macOS e Linux, `%USERPROFILE%\.claude\skills\` no Windows):

```bash
cd ~/.claude/skills
git clone https://github.com/gustavo-mazur/sbc-article-skill.git sbc-article
```

O nome da pasta deve ser `sbc-article`, igual ao `name` do [`SKILL.md`](SKILL.md). Para renderizar o artigo final você precisa de uma distribuição LaTeX (opcional).

## Exemplo de uso

> "Ajude-me a organizar meus resultados experimentais no padrão de seção da SBC."

A skill segue o workflow `organize-data`, que conduz as perguntas sobre seus dados e organiza a seção, sem inventar resultados.

## Quando não usar

- Para gerar um artigo completo a partir de um tema.
- Para eventos fora da SBC, com outro modelo (o template e as normas aqui são os da SBC).
- Como substituto de revisão por orientador ou pares.

## Como a skill é organizada

A skill carrega o conhecimento sob demanda (divulgação progressiva), para não encher o contexto do agente:

```text
sbc-article-skill/
├── SKILL.md          # princípios, menu de entrada e roteamento
├── references/       # normas SBC, escrita acadêmica em português, citações, Qualis, ética de IA
├── workflows/        # os 8 procedimentos acima
├── templates/        # DoD, rubrica de qualidade, template completo e de seções
├── ARCHITECTURE.md   # decisões de design
└── CONTRIBUTING.md
```

O design está detalhado em [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Contribuindo

Contribuições de templates para eventos específicos da SBC (SBES, SIBGRAPI, IHC e outros) e correções nas referências são bem-vindas. Veja [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Licença

MIT. Veja [`LICENSE`](LICENSE).
