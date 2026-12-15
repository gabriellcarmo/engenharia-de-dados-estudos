# Consultas com WHERE e texto
 
**Fonte:** SQLBolt, lição 3 (Queries with constraints, Pt. 2)
 
## O que aprendi
 
- Como o WHERE filtra colunas de texto:
  - `=` e `!=` comparam o texto inteiro.
  - `LIKE` procura um padrão, e `NOT LIKE` funciona como o oposto. Dentro do padrão, usamos dois curingas: `%` e `_`, explicados abaixo.
  - `IN` verifica se o valor da coluna está em uma lista de valores entre parênteses, por exemplo `director IN ('John Lasseter', 'Andrew Stanton')`. `NOT IN` faz o oposto: traz as linhas cujo valor não está na lista.
- Para que serve o LIKE: LIKE serve para achar um padrão e não um valor exato.
- O que fazem os símbolos `%` e `_`: o símbolo `%` substitui qualquer quantidade de caracteres, inclusive nenhuma. Já o `_` substitui exatamente um caractere.
- Como escrevo um valor de texto numa consulta: para escrever um texto precisamos usar aspas, para o SQL entender que é um valor e não uma coluna. Número podemos escrever direto (`year = 2003`).
 
## Exercícios do SQLBolt
 
### Exercício 3: Movies
 
```sql
-- Tarefa 1: encontre todos os filmes de Toy Story
SELECT title
FROM movies
WHERE title LIKE 'Toy%';
```
 
```sql
-- Tarefa 2: encontre todos os filmes dirigidos por John Lasseter
SELECT *
FROM movies
WHERE director = 'John Lasseter';
```
 
```sql
-- Tarefa 3: encontre todos os filmes (e diretores) não dirigidos por John Lasseter
SELECT title, director
FROM movies
WHERE director != 'John Lasseter';
```
 
```sql
-- Tarefa 4: encontre todos os filmes WALL-*
SELECT *
FROM movies
WHERE title LIKE 'WALL-%';
```
 
## Testes de fixação
 
### Teste 1: texto sem aspas
 
Rode uma consulta com o texto entre aspas e outra sem as aspas:
 
```sql
SELECT title, director
FROM movies
WHERE director = 'John Lasseter';
```
 
```sql
SELECT title, director
FROM movies
WHERE director = John Lasseter;
```
 
**O que mudou no resultado:** ao rodar a consulta com as aspas, o SQL mostrou exatamente os filmes do diretor John Lasseter. Na consulta sem as aspas, o SQL não leu "John Lasseter" como um texto: ele leu "John" como se fosse o nome de uma coluna e "Lasseter" como uma palavra solta, e por isso apresentou erro.
 
**Mensagem de erro que apareceu na segunda:** Incomplete SQL query.
 
**O que ela me diz sobre como o SQL lê um valor de texto:** sem as aspas, o SQL tenta interpretar cada palavra como parte do comando ou como o nome de uma coluna, e a consulta fica sem sentido. As aspas avisam que aquele trecho é um valor de texto, com o espaço e tudo. A mensagem de erro foi curta e não disse o que faltava, então cabe a mim reler a consulta e achar o problema.
 
### Teste 2: o `%` e o `_`
 
Rode as duas consultas, que só trocam o símbolo:
 
```sql
SELECT title
FROM movies
WHERE title LIKE 'Toy Story%';
```
 
```sql
SELECT title
FROM movies
WHERE title LIKE 'Toy Story_';
```
 
**Quantas linhas cada uma retornou:** a primeira consulta retornou 3 linhas, porque o curinga `%` aceita qualquer quantidade de caracteres depois de "Toy Story", inclusive nenhuma, e por isso apareceram todos os filmes que começam com esse nome. A segunda não retornou nenhuma linha, porque o `_` aceita exatamente um caractere, e nos títulos "Toy Story 2" e "Toy Story 3" existem dois caracteres depois de "Toy Story" (o espaço e o número), enquanto em "Toy Story" não existe nenhum.
 
**Qual a diferença entre o `%` e o `_`:** o `%` substitui qualquer quantidade de caracteres, inclusive nenhum, e o `_` substitui exatamente um caractere.
 
### Teste 3: `=` versus `LIKE` com maiúsculas e minúsculas
 
Rode as duas consultas, trocando só o operador:
 
```sql
SELECT title
FROM movies
WHERE title = 'toy story';
```
 
```sql
SELECT title
FROM movies
WHERE title LIKE 'toy story';
```
 
**O que mudou no resultado:** a consulta com `=` retornou 0 linhas, porque o `=` compara o texto exatamente como foi escrito, e 'toy story' em minúsculo não é igual a "Toy Story". A consulta com `LIKE` retornou 1 linha, o filme "Toy Story", porque o `LIKE` não diferenciou maiúsculas de minúsculas.
 
**O que isso me diz sobre como o `=` e o `LIKE` tratam maiúsculas e minúsculas:** o `=` diferencia maiúsculas de minúsculas, e o `LIKE`, neste banco, não diferencia. Esse comportamento do `LIKE` é do SQLite, que o SQLBolt usa. Em outros bancos pode ser diferente: no PostgreSQL, por exemplo, o `LIKE` diferencia maiúsculas de minúsculas, e existe o `ILIKE` para ignorar a diferença.
 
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
-- 1. nome e ano dos filmes cujo nome começa com 'Thor'
 
SELECT nome, ano_lancamento
FROM filmes_marvel
WHERE nome LIKE 'Thor%';
```
 
```sql
-- 2. nome dos filmes cujo nome contém 'Man'
 
SELECT nome
FROM filmes_marvel
WHERE nome LIKE '%Man%';
```
 
```sql
-- 3. nome dos filmes cujo nome NÃO contém 'The'
 
SELECT nome
FROM filmes_marvel
WHERE nome NOT LIKE '%The%';
```
 
## Dúvidas
 
### Como o `LIKE` e os curingas funcionam
 
**Dúvida:** fiquei confuso com a explicação da aula no site. Como o `LIKE` e os curingas funcionam?
 
**O que entendi:** o `LIKE` procura um padrão dentro do texto, e não um valor exato. O `%` aceita qualquer quantidade de caracteres, e o `_` aceita exatamente um. A posição do curinga muda o resultado: `'Thor%'` encontra nomes que começam com "Thor", `'%Man%'` encontra nomes que têm "Man" em qualquer posição, e `'%Thor'` encontra nomes que terminam com "Thor".
 
### O `%` só funciona no `LIKE`
 
**Dúvida:** posso usar o `%` com `=` ou `!=`?
 
**O que entendi:** não. Quando escrevi `nome = '%Thor'` e `nome != '%The%'`, o SQL leu o `%` como um caractere comum e comparou o texto inteiro, então o resultado não fez o que eu queria. Os curingas só funcionam dentro do `LIKE` e do `NOT LIKE`.
 
### Onde vai o ponto e vírgula
 
**Dúvida:** por que a consulta da Tarefa 1 deu problema quando coloquei o `;` depois do `FROM`?
 
**O que entendi:** o `;` marca o fim do comando. Com ele depois do `FROM movies`, o SQL entendeu que a consulta terminava ali, e o `WHERE` ficou solto, como um comando incompleto. O `;` vai uma única vez, depois da última linha da consulta.
 
### `NOT LIKE` ou `!=`
 
**Dúvida:** na Tarefa 3, uso `NOT LIKE` ou `!=`?
 
**O que entendi:** os dois funcionam quando o texto é completo e não tem curinga. Mas, se eu sei o nome exato, o `!=` é mais claro. O `NOT LIKE` fica para padrões com `%` ou `_`, como `NOT LIKE '%The%'`.
 
### Por que o Black Panther sumiu do `NOT LIKE '%The%'`
 
**Dúvida:** o filme "Black Panther: Wakanda Forever" não tem a palavra "The" no nome. Por que ele não aparece no resultado da consulta 3?
 
**O que entendi:** o padrão `'%The%'` procura a sequência de letras "the" em qualquer posição do nome, inclusive no meio de uma palavra, e não só a palavra "The" sozinha. Em "Panther" existe "the" (Pan**the**r), e como o `LIKE` não diferencia maiúsculas de minúsculas, esse filme é encontrado pelo padrão e sai do resultado do `NOT LIKE`.