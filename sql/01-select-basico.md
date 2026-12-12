# SELECT básico
 
**Fonte:** SQLBolt, lição 1 (SELECT queries 101)
 
## O que aprendi
 
- SELECT é utilizado para escolher as colunas que quero ver.
- FROM é o local de onde o SQL retira os dados escolhidos pelo SELECT.
- Se quisermos recuperar todas as colunas de dados de uma tabela, usamos o asterisco (*) em vez de listar todos os nomes das colunas individualmente.
 
## Exercícios do SQLBolt
 
### Exercício 1: Movies
 
```sql
-- Tarefa 1: encontrar o título de cada filme
SELECT title
FROM movies;
```
 
```sql
-- Tarefa 2: encontrar o diretor de cada filme
SELECT director
FROM movies;
```
 
```sql
-- Tarefa 3: encontrar o título e o diretor de cada filme
SELECT title, director
FROM movies;
```
 
```sql
-- Tarefa 4: encontrar o título e o ano de cada filme
SELECT title, year
FROM movies;
```
 
```sql
-- Tarefa 5: encontrar todas as informações de cada filme
SELECT *
FROM movies;
```
 
## Testes de fixação
 
### Teste 1: trocar a ordem das colunas
 
```sql
SELECT director, title
FROM movies;
```
 
**O que mudou no resultado:** ao trocar a ordem das colunas no SQL, na visualização elas também alteraram sua ordem.
 
### Teste 2: nome de coluna errado
 
```sql
SELECT titel
FROM movies;
```
 
**Mensagem de erro que apareceu:** No such column: titel
 
**O que ela me diz sobre o problema:** ao procurar a coluna digitada, não foi possível localizá-la, pois ela não faz parte da tabela "movies".
 
### Teste 3: o asterisco (*)
 
**O que o `*` faz que eu não conseguiria só listando colunas à mão numa tabela de 50 colunas:** utilizando o * conseguimos poupar o trabalho de digitar 50 colunas, uma a uma, ajudando também caso não soubéssemos os nomes das colunas.
 
## Meu exemplo
 
Tabela `filmes_marvel` (filmes do MCU lançados de 2022 a 2026; bilheteria mundial em milhões de dólares):
 
| nome | ano_lancamento | bilheteria_milhoes_usd |
|---|---|---|
| Doctor Strange in the Multiverse of Madness | 2022 | 955.8 |
| Thor: Love and Thunder | 2022 | 760.9 |
| Black Panther: Wakanda Forever | 2022 | 859.2 |
| Ant-Man and the Wasp: Quantumania | 2023 | 476.1 |
| Guardians of the Galaxy Vol. 3 | 2023 | 845.6 |
| The Marvels | 2023 | 206.1 |
| Deadpool & Wolverine | 2024 | 1338.1 |
| Captain America: Brave New World | 2025 | 415.1 |
| Thunderbolts* | 2025 | 382.4 |
| The Fantastic Four: First Steps | 2025 | 521.9 |
| Spider-Man: Brand New Day | 2026 | 2400.0 |
 
Minhas consultas:
 
```sql
-- 1. só os nomes dos filmes
SELECT nome
FROM filmes_marvel;
 
-- 2. nome e ano de lançamento
SELECT nome, ano_lancamento
FROM filmes_marvel;
 
-- 3. todas as informações
SELECT *
FROM filmes_marvel;
```