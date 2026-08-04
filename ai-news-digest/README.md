# AI News Digest — Boletim diário de IA

Especificação da rotina automática que resume as principais notícias de
Inteligência Artificial das últimas 24h, todos os dias às 8h (horário de
Brasília).

## Configuração

- **Frequência:** diária, 8h (America/Sao_Paulo, UTC-3)
- **Entrega:** publicação de um artifact HTML (estilo boletim), em sessão
  nova a cada execução, com notificação push/e-mail quando ficar pronto
- **Prioridade:** impacto real sobre hype

## Fontes

### Releases oficiais
- OpenAI
- Anthropic
- Google DeepMind
- Meta AI
- Mistral

### Internacional (EUA, Europa, Ásia)
1. MIT Technology Review (EUA)
2. The Information (EUA — bastidores/funding)
3. VentureBeat AI (EUA — lançamentos enterprise)
4. TechCrunch AI (EUA)
5. Wired AI (EUA)
6. Sifted (Europa — startups/IA europeia)
7. Euronews Tech/AI (Europa)
8. Nikkei Asia (Ásia — negócios/IA)
9. South China Morning Post Tech (Ásia — China: DeepSeek, Alibaba, Qwen etc.)
10. RadarAI (foco em modelos chineses open-source: DeepSeek, Qwen, Kimi, GLM)

### Brasil
1. CNN Brasil (seção IA)
2. AI Factory News (Distrito)
3. IAí? (newsletter O Globo)
4. MIT Technology Review Brasil
5. Olhar Digital (seção IA)
6. Startups.com.br (cobertura IA)
7. Exame (newsletter IA)
8. TecMundo (seção IA)
9. Valor Econômico (IA/tecnologia)
10. AI Drop (newsletter)

## Prompt da rotina

```
Todo dia às 8h, busque e resuma as principais notícias sobre IA das
últimas 24h. Fontes prioritárias: releases oficiais da OpenAI, Anthropic,
Google DeepMind, Meta AI e Mistral; fontes internacionais — MIT Technology
Review, The Information, VentureBeat AI, TechCrunch AI, Wired, Sifted,
Euronews Tech, Nikkei Asia, South China Morning Post Tech, RadarAI; fontes
Brasil — CNN Brasil, AI Factory News, IAí?, MIT Technology Review Brasil,
Olhar Digital, Startups.com.br, Exame, TecMundo, Valor Econômico, AI Drop.
Organize o resumo em 3 blocos: Releases oficiais, Internacional, Brasil.
Máximo 2 linhas por notícia, com link. Priorize impacto real sobre hype.
Publique o resultado como um artifact HTML em formato de boletim.
```

## Design visual

O layout aprovado (amostra em `template.html`, mesmo arquivo que a rotina
usa como referência de estrutura HTML/CSS):

- **Fundo branco** no modo claro (`--paper: #FFFFFF`); modo escuro em
  `#15181B`, alternando via `prefers-color-scheme` + `data-theme`.
- Masthead centralizado: eyebrow mono, título serif ("AI News Digest"),
  uma barra **tricolor** de 66×4px (uma cor por bloco) e subtítulo mono
  com a data.
- Cada bloco tem cor própria: **Releases oficiais** verde `#146B5C`,
  **Internacional** azul-índigo `#33447A`, **Brasil** âmbar `#9C5216`
  (tons mais claros no modo escuro).
- Cada notícia é um **card** branco com sombra sutil, borda esquerda de
  3px na cor do bloco, selo (pill) mono com o nome da fonte, texto de até
  2 linhas e link mono com seta "→".
- Tipografia: serif (ui-serif/Georgia) para título e cabeçalhos de bloco,
  sans-serif do sistema para o corpo, monoespaçada para rótulos e links.

## Automação

A rotina é executada via Routine (scheduled trigger) do Claude Code
Remote, com `cron_expression = "0 11 * * *"` (11:00 UTC = 8h em
America/Sao_Paulo), `create_new_session_on_fire = true` e notificações de
push/e-mail habilitadas. Fontes são apenas públicas/web — sem leitura de
caixa de entrada.

### Sobre incluir newsletters por e-mail (Gmail)

Testado e descartado por ora: nesta organização, Routines com sessão nova
a cada disparo (`create_new_session_on_fire = true`) não podem carregar
conectores MCP (ex.: Gmail) — a API rejeita o parâmetro `connectors`. A
única forma de ler e-mail seria vincular a rotina a uma sessão existente
(sem `create_new_session_on_fire`), mas aí perde-se a notificação de
push/e-mail de conclusão (a API só permite notificações em rotinas de
sessão nova). Optou-se por manter o esquema atual (só web, com aviso).
Se quiser revisitar, alternativas: (a) trocar para sessão vinculada e
abrir mão do aviso, ou (b) criar a rotina com conector pela UI de Routines
do claude.ai, se ela suportar essa combinação.

O prompt da rotina (`update_trigger`) inclui a especificação visual acima
diretamente, para que cada edição gerada siga o mesmo design aprovado.
