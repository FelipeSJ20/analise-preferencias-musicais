# Se Liga na Música — Preferências Musicais por Cidade e Dia da Semana

## Contexto e problema
Testar se o comportamento de consumo de música difere entre duas cidades (Springfield e Shelbyville) e entre dias da semana (segunda, quarta e sexta-feira), a partir de registos de reprodução de um serviço de streaming.

## Dados utilizados
`music_project_en.csv` (incluído, ~4,6 MB): registos de reproduções com utilizador, faixa, artista, género, cidade e dia/hora. O notebook faz a visão geral, corrige cabeçalhos, trata valores ausentes (substituídos por `'unknown'` em faixa/artista/género) e remove duplicados explícitos e implícitos (variantes de `hiphop` normalizadas).

## Métodos e ferramentas
Python e pandas: limpeza de cabeçalhos (snake_case), valores ausentes, duplicados, `groupby` e função própria de contagem por cidade e dia.

## Principais resultados
- Foram removidos 3.826 duplicados explícitos na preparação dos dados.
- Springfield consome muito mais música do que Shelbyville nos dias analisados.
- Os padrões semanais são opostos: em Springfield o consumo é mais alto à segunda e à sexta e cai à quarta; em Shelbyville é mais constante, com pico à quarta e valores menores à segunda e à sexta. A hipótese de diferença de comportamento entre cidades foi considerada confirmada.

## Como correr

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Limitações
Comparação descritiva de contagens em apenas três dias da semana, sem teste estatístico formal; conclusões sobre cidades inteiras a partir de uma amostra de utilizadores do serviço devem ser lidas com cautela.

---
*Projeto do bootcamp de Análise de Dados da TripleTen (2026), aprovado na revisão. Autor: Felipe Silva de Jesus.*
