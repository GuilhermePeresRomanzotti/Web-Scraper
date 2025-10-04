# Web Scraper de Filmes Populares do IMDb

Um simples web scraper em Python que extrai informações sobre os filmes mais populares do IMDb.

## Descrição

Este projeto consiste em um web scraper que acessa a página de filmes populares do IMDb e extrai as seguintes informações:
- Título do filme
- Ano de lançamento
- Duração
- Classificação indicativa
- Link para a página do filme

Os dados extraídos são salvos em um arquivo CSV para análise posterior.

## Funcionalidades

- Extração automática de dados de filmes populares do IMDb
- Tratamento de erros para garantir a robustez do scraper
- Pausas aleatórias para evitar bloqueios de IP
- Salvamento dos dados em formato CSV

## Requisitos

- Bibliotecas Python listadas em `requirements.txt`:
  - requests
  - beautifulsoup4
  - pandas
  - matplotlib

## Instalação

1. Clone este repositório:
```bash
git clone https://github.com/seu-usuario/web-scraper-imdb.git
cd web-scraper-imdb
```

2. Instale as dependências:
```bash
pip install -r requirements.txt
```

## Como usar

Execute o script principal:
```bash
python projeto_web_scraper
```

Os dados extraídos serão salvos na pasta `dados` em um arquivo CSV chamado `filmes_populares_imdb.csv`.