# Projeto-TripleTen-Livros-com-Sql
 # 📚 Análise de Dados de Livros com SQL

## 📌 Sobre o projeto

Este projeto foi desenvolvido durante minha formação em Análise de Dados na TripleTen Brasil.

O objetivo foi realizar uma análise de um banco de dados de uma plataforma de livros, utilizando SQL para explorar informações sobre livros, autores, editoras, avaliações e resenhas de leitores.

A análise buscou identificar informações relevantes sobre o catálogo e o comportamento dos usuários, respondendo a perguntas de negócio por meio de consultas SQL.

## 🎯 Objetivos

- Analisar os livros publicados após o ano 2000.
- Identificar a quantidade de avaliações e a nota média de cada livro.
- Descobrir qual editora publicou mais livros com mais de 50 páginas.
- Identificar o autor com a maior média de avaliações.
- Analisar o comportamento dos usuários por meio das avaliações e resenhas.

## 🛠️ Ferramentas utilizadas

- SQL
- Banco de dados relacional
- Jupyter Notebook

## 🗄️ Estrutura do banco de dados

O projeto utiliza um banco de dados relacional composto por cinco tabelas principais:

- **Books:** informações sobre os livros, incluindo título, autor, editora e quantidade de páginas.
- **Authors:** informações sobre os autores.
- **Publishers:** informações sobre as editoras.
- **Ratings:** avaliações realizadas pelos usuários.
- **Reviews:** resenhas escritas pelos leitores.

As tabelas foram relacionadas por meio de identificadores, permitindo cruzar informações e realizar consultas mais completas.

## 🔎 Consultas realizadas

### 1. Livros publicados após 1º de janeiro de 2000

Consulta para identificar quantos livros foram publicados após essa data, permitindo analisar a composição mais recente do catálogo.

### 2. Avaliações dos livros

Análise da quantidade de avaliações e da nota média recebida por cada livro, permitindo observar a opinião dos leitores.

### 3. Editora com mais livros publicados

Identificação da editora responsável pelo maior número de livros com mais de 50 páginas.

### 4. Autor com a maior média de avaliações

Identificação do autor com a maior média de avaliações, considerando apenas os livros que receberam pelo menos 50 avaliações.

### 5. Comportamento dos usuários

Cálculo da média de resenhas realizadas por usuários que avaliaram mais de 50 livros, buscando compreender o comportamento dos leitores mais ativos.

## 📊 Principais resultados

A análise permitiu explorar um catálogo com aproximadamente 1.000 livros e identificar informações relevantes sobre editoras, autores e avaliações.

Um dos resultados identificados foi que a editora Penguin Books apresentou a maior quantidade de livros com mais de 50 páginas, totalizando 42 livros.

As demais consultas permitiram analisar a popularidade dos títulos, a avaliação dos leitores e o comportamento dos usuários da plataforma.

## 💡 Conclusão

O projeto demonstrou como o SQL pode ser utilizado para consultar, organizar e analisar grandes conjuntos de informações armazenadas em bancos de dados relacionais.

Por meio das consultas, foi possível responder a diferentes perguntas de negócio e extrair informações relevantes sobre o catálogo de livros e os leitores.

Essa experiência contribuiu para desenvolver meus conhecimentos em consultas SQL, relacionamentos entre tabelas, agregações, filtros e análise de dados.

## ▶️ Como explorar o projeto

O projeto está documentado em um notebook Jupyter, no qual as consultas SQL estão organizadas e acompanhadas de suas respectivas análises e conclusões.

O notebook permite acompanhar o desenvolvimento das consultas, compreender a lógica utilizada e observar os resultados obtidos em cada etapa.

## 👨‍💻 Autor

Projeto desenvolvido por Bruno Mussa durante a formação em Análise de Dados da TripleTen Brasil.

**Ferramentas e conhecimentos:** SQL | Python | Excel | Tableau | Power BI
