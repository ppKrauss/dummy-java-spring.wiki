
## No maven
Qualquer um desses comandos deveria funcionar com o `pom.xml` gerado pelo Roo:

* `mvn test`
* `mvn install`: também faz `test` .. gera SQL?
* `mvn generate-resources`:  gerou SQL!

Para gerar por reengenharia, usar por exemplo

```sql
CREATE SCHEMA test;
CREATE TABLE test.t1 (
  id serial NOT NULL PRIMARY KEY, 
  a integer DEFAULT 99 NOT NULL CHECK(a>1)
);
CREATE TABLE test.t2 (
  id serial NOT NULL PRIMARY KEY, 
  id1 integer NOT NULL DEFAULT 1 REFERENCES test.t1(id),
  id_pet bigint REFERENCES pet(id),
  a integer NOT NULL, 
  txt text NOT NULL DEFAULT 'hello', 
  jpure JSON, 
  jbin JSONb, 
  t xml
);
```