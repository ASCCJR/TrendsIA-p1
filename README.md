# P1 — análise de viabilidade no atendimento estudantil

O projeto avalia onde um LLM pode ajudar no atendimento de uma instituição
de ensino digital, onde uma alternativa simples é suficiente e o que deve
permanecer sob responsabilidade humana. O experimento classifica o assunto de
mensagens fictícias e compara versões de prompt com uma regra de palavras-chave
e uma tabela determinística de encaminhamento.

Projeto individual da Capacitação em Agentes de IA — TrendsIA, do Núcleo
Softex Campinas.

## Análise e evidências

- [Memorando técnico](MEMORANDO_TECNICO.md) — resumo executivo, decomposição do
  atendimento, funcionalidades aprofundadas, resumo dos experimentos, riscos e
  controles, recomendações, decisão sobre piloto, uso de IA e reflexão final.
- [Casos e critérios do Básico](exemplos/casos-basico.md) e
  [resultados na Groq](evidencias/basico-groq.md) (B01–B03, saídas integrais).
- [Primeira execução com Gemini](evidencias/primeira-execucao-gemini.md) —
  verificação inicial da integração pela API Gemini.
- [Comparação do Intermediário](evidencias/intermediario-gemini.md) — protocolo,
  três versões de prompt (24 chamadas no Gemini), alternativa de palavras-chave
  e tabela de encaminhamento no I08.
- [Validação adicional](evidencias/validacao-gemini.md) — 16 chamadas comparando
  V1 e V3 em oito mensagens inéditas geradas em conversa separada.

## Estrutura dos arquivos

- `MEMORANDO_TECNICO.md`: documento principal com análise, evidências e decisão.
- `executar_prompt.py`: executor em Python (biblioteca padrão) para chamadas
  independentes à API Gemini.
- `.env.example`: modelo de variáveis de ambiente para a API Gemini.
- `prompts/`: versões iterativas do prompt de classificação
  ([`v1.txt`](prompts/v1.txt), [`v2.txt`](prompts/v2.txt) e
  [`v3.txt`](prompts/v3.txt)).
- `exemplos/`: conjuntos fictícios e gabaritos fixados antes da execução
  ([`casos-basico.md`](exemplos/casos-basico.md),
  [`casos-intermediario.json`](exemplos/casos-intermediario.json) e
  [`casos-validacao.json`](exemplos/casos-validacao.json)).
- `evidencias/`: protocolos, tabelas e registros integrais das saídas
  ([`basico-groq.md`](evidencias/basico-groq.md),
  [`primeira-execucao-gemini.md`](evidencias/primeira-execucao-gemini.md),
  [`intermediario-gemini.md`](evidencias/intermediario-gemini.md),
  [`intermediario-gemini.jsonl`](evidencias/intermediario-gemini.jsonl),
  [`validacao-gemini.md`](evidencias/validacao-gemini.md) e
  [`validacao-gemini.jsonl`](evidencias/validacao-gemini.jsonl)).

## Ferramentas e reprodução

- **Ferramentas utilizadas:** API da Groq (`openai/gpt-oss-120b`) no Básico;
  API do Google Gemini (`gemini-4-hydrogen`, raciocínio `low`) na integração,
  no Intermediário e na validação adicional; Python 3.12+ (biblioteca padrão) e
  `uv` para execução local com `.env`.

Execute os comandos a partir da raiz do repositório:

1. Copie [`.env.example`](.env.example) para `.env` na raiz e preencha
   `GEMINI_API_KEY` com sua chave do
   [Google AI Studio](https://aistudio.google.com/docs/api-key).
2. Ajuste `GEMINI_MODEL` e `GEMINI_THINKING_LEVEL` se desejar outra
   configuração (o experimento usa `gemini-4-hydrogen` e `low`).
3. Execute um prompt com uma mensagem fictícia:

Windows (PowerShell):

```powershell
uv run --env-file .env python executar_prompt.py prompts/v3.txt `
  "Meu status aparece como pendente no portal. Isso pode me impedir de começar as aulas?"
```

Linux / WSL / Git Bash:

```bash
uv run --env-file .env python executar_prompt.py prompts/v3.txt \
  'Meu status aparece como pendente no portal. Isso pode me impedir de começar as aulas?'
```

O script substitui `{{mensagem}}` pelo texto do caso e envia uma solicitação
independente. O terminal mostra a configuração em `stderr` e a resposta do
modelo em `stdout`, que pode ser redirecionada para um arquivo.

## Marcos (tags) e vídeo

- [`p1-basico`](https://github.com/ASCCJR/TrendsIA-p1/tree/p1-basico) — análise
  inicial, critérios e três testes na Groq com V1.
- [`p1-intermediario`](https://github.com/ASCCJR/TrendsIA-p1/tree/p1-intermediario) —
  oito casos, três versões de prompt no Gemini e comparação com alternativa sem IA.
- **Avançado (`p1-avancado`) e vídeo de demonstração:** em fechamento; todas as
  marcações ficam disponíveis em [tags do projeto](https://github.com/ASCCJR/TrendsIA-p1/tags).

**Autor:** Antonio Sergio Castro de Carvalho Junior.
