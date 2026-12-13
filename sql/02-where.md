# Consultas com WHERE
 
**Fonte:** SQLBolt, lição 2 (Queries with constraints, Pt. 1)
 
## O que aprendi
 
- Para que serve o WHERE: usamos WHERE para impedir que determinados resultados sejam buscados na consulta. É aplicado a cada linha de dados, verificando se os valores devem ser exibidos ou não.
- Operadores de comparação: `=`, `!=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `NOT BETWEEN`, `IN`, `NOT IN`.
- Operadores lógicos, que conectam condições: `AND`, `OR`.
- Como usar o BETWEEN e o IN: o BETWEEN usa dois limites ligados por AND, e o IN recebe uma lista de valores entre parênteses.
 
## Exercícios do SQLBolt
 
### Exercício 2: Movies
 
```sql
-- Tarefa 1: encontre o filme com uma linha id de 6
SELECT *
FROM movies
WHERE id = 6;
```
 
```sql
-- Tarefa 2: encontre os filmes lançados nos anos entre 2000 e 2010
SELECT *
FROM movies
WHERE year BETWEEN 2000 AND 2010;
```
 
```sql
-- Tarefa 3: encontre os filmes não lançados nos anos entre 2000 e 2010
SELECT *
FROM movies
WHERE year NOT BETWEEN 2000 AND 2010;
```
 
```sql
-- Tarefa 4: encontre os primeiros 5 filmes da Pixar e seu ano de lançamento
SELECT title, year
FROM movies
WHERE id BETWEEN 1 AND 5;
```
 
## Testes de fixação
 
### Teste 1: a ordem das cláusulas
 
```sql
SELECT title
WHERE year > 2000
FROM movies;
```
 
**Mensagem de erro que apareceu:** Incomplete SQL query. No SQL, as mensagens de erro costumam ser vagas, sendo necessário analisar os dados digitados e identificar o erro.
 
**O que ela me diz sobre a ordem do SELECT, FROM e WHERE:** no SQL a ordem correta é: SELECT, FROM, WHERE. Com o WHERE vindo antes do FROM, o SQL não sabe de onde tirar as informações solicitadas no WHERE, pois ele precisa do local exato para retirar as informações.
 
### Teste 2: igual versus diferente
 
Rode a mesma consulta duas vezes, trocando só o operador:
 
```sql
SELECT title, year
FROM movies
WHERE year = 2003;
```
 
```sql
SELECT title, year
FROM movies
WHERE year != 2003;
```
 
**O que mudou no resultado:** a primeira consulta apresenta somente os filmes lançados no ano de 2003. Na segunda, são mostrados todos os filmes da tabela, excluindo apenas os filmes lançados em 2003.
 
**Conferência pela contagem:** a primeira consulta retornou 1 linha e a segunda retornou 13. A soma é 14, o mesmo total de filmes da tabela. Isso mostra que `=` e `!=` dividem a tabela em duas partes que juntas formam o todo.
 
### Teste 3: BETWEEN inclui os extremos?
 
```sql
SELECT title, year
FROM movies
WHERE year BETWEEN 2000 AND 2005;
```
 
**O resultado inclui os filmes de 2000 e de 2005? Como eu conferi:** não é possível concluir, pois o resultado só trouxe 2001, 2003 e 2004, portanto não é possível verificar se os limites da busca entrariam. Isso pode se dar pelo simples fato de não existirem filmes com data de lançamento nestes anos.
 
Realizando outro teste, usando os anos de 2001 e 2004 como limites (anos que já sabemos que existem filmes na tabela), é possível verificar que os limites aparecem.
 
```sql
SELECT title, year
FROM movies
WHERE year BETWEEN 2001 AND 2004;
```
 
**Resultado:**
 
| title | year |
|---|---|
| Monsters, Inc. | 2001 |
| Finding Nemo | 2003 |
| The Incredibles | 2004 |
 
O resultado trouxe 3 linhas, e os filmes de 2001 e de 2004 (os dois limites) aparecem. Por isso, o `BETWEEN` inclui os extremos.
 
**Como eu escreveria a mesma consulta sem o BETWEEN:** utilizaria os operadores de comparação. A forma traduzida do SQL ficaria desta forma: o ano é maior ou igual a 2000 e o ano é menor ou igual a 2005.
 
```sql
SELECT title, year
FROM movies
WHERE year >= 2000 AND year <= 2005;
```
 
## Dúvidas
 
### Como escrever o `BETWEEN` (Tarefa 2)
 
**Dúvida:** minha consulta com `BETWEEN` deu erro. O que estava errado?
 
**O que entendi:** eu errei em três pontos: a grafia do operador, um `=` sobrando ao lado dele e o `;` que faltava no fim. O `BETWEEN` já faz a comparação sozinho, então não leva `=`. A forma certa é:
 
```sql
SELECT *
FROM movies
WHERE year BETWEEN 2000 AND 2010;
```
 
**Como evitar:** comparar a minha consulta, letra por letra, com uma que já funcionou e ler a palavra que a mensagem de erro cita.
 
### Como pedir "os primeiros 5 filmes" (Tarefa 4)
 
**Dúvida:** ainda não vi a palavra utilizada no SQL para realizar este filtro. Como filtro só os 5 primeiros?
 
**O que entendi:** preciso de uma coluna que numere as linhas em sequência. Nessa tabela é a coluna `id`, então filtro os números de 1 a 5:
 
```sql
SELECT title, year
FROM movies
WHERE id BETWEEN 1 AND 5;
```
 
Como a tarefa pede só duas informações, listo as duas colunas, e não uso o `*`. Mais adiante, vou ver `ORDER BY` e `LIMIT`, que são a forma mais usada de pedir os primeiros registros.
 
### A ordem das cláusulas
 
**Dúvida:** por que o SQL deu erro quando coloquei o `WHERE` antes do `FROM`?
 
**O que entendi:** a ordem correta é `SELECT`, `FROM`, `WHERE`. O `WHERE` filtra linhas de uma tabela, então o SQL precisa saber de qual tabela vêm os dados antes de filtrar. A mensagem de erro ("Incomplete SQL query") foi vaga e não disse a ordem certa. No SQL, é comum ter que deduzir o erro lendo a própria consulta.
 
### Conferir uma consulta pela contagem de linhas
 
**Dúvida:** como saber que `=` e `!=` realmente se complementam?
 
**O que entendi:** contando as linhas. A consulta com `year = 2003` retornou 1 linha, e a com `year != 2003` retornou 13. A soma é 14, o total de filmes da tabela. Cada filme cai em um dos dois grupos, e nunca nos dois. Se a soma não fechar, é um sinal para investigar o que ficou de fora.
 
### Escrever o `BETWEEN` com operadores de comparação
 
**Dúvida:** como escrevo a mesma consulta sem o `BETWEEN`?
 
**O que entendi:** traduzo o `BETWEEN` para duas condições ligadas por `AND`, repetindo a coluna nas duas:
 
```sql
SELECT title, year
FROM movies
WHERE year >= 2000 AND year <= 2005;
```
 
O "ou igual" (`>=` e `<=`) é o que faz os limites entrarem no resultado, igual ao `BETWEEN`.