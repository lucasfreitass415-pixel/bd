# Changelog – Grupo 13

## Fase 2

### Alterações na Parte 1 (Descrição e Modelagem Conceitual)

#### Diagrama ER

* **Atributos Multivalorados:** atributos multivalorados removidos, pois nos dados originais estão sendo representados por uma só string separada por vírgulas.
* **Cardinalidade de PESSOA para EQUIPE:** cardinalidade corrigida de PESSOA 1 : M EQUIPE para PESSOA N : M EQUIPE.
* **Relacionamento ELENCO (Obra–Equipe):** cardinalidade corrigida de
Equipe 1 : M Filmes/Series para Filmes/Series 1 : N Equipe. A
participação de Equipe passou a ser total (linha dupla) e a de
Filmes/Series permanece parcial. Além disso, equipe passou a ser entidade forte, tendo uma chave única chamada idEquipe e ordem deixou de ser chave fraca e passou a ser atributo comum.

## Fase 3

### Alterações na Parte 1 (Descrição e Modelagem Conceitual)

#### Diagrama ER

* **EQUIPE remodelada como relacionamento:** a entidade EQUIPE e os
relacionamentos FAZ\_PARTE (Pessoa–Equipe) e ELENCO (Equipe–Obra) foram
substituídos pelo relacionamento N:M **PARTICIPA** entre PESSOA e OBRA, com os
atributos ordem, categoria, trabalho e personagem. Cada participação liga
exatamente uma pessoa a uma obra, o que elimina as cardinalidades e
participações incoerentes da versão anterior. Participação parcial dos dois lados.
* **Novo relacionamento CONHECIDO\_POR (N:M, PESSOA–OBRA):** representa as obras
pelas quais a pessoa é reconhecida. Antes aparecia apenas como a coluna "obras"
no dicionário de dados, sem estar no DER.
* **Atributos multivalorados restaurados:** `genero` (OBRA) e `profissao`
(PESSOA) voltaram a ser multivalorados, de acordo com a descrição do domínio,
o que desfaz a alteração da Fase 2. A separação dos valores por vírgula passou
a ser tratada no processo de carga.
* **`trabalho` e `personagem` como atributos simples:** nos dados de origem cada
participação tem um único trabalho e um único personagem.
* **Avaliação como atributo composto:** `avaliacao` = {notaMedia, qtdVotos}.
* **Chave parcial de VERSÃO:** `ordem` foi substituída por `regiao` (código do
país/região), conforme sugestão do professor. O atributo `eTituloOriginal` foi
removido, pois o título original já é atributo de OBRA.
* **Renomeações:** entidade FILMES/SERIES → **OBRA**; os dois relacionamentos
chamados FAZ\_PARTE → **POSSUI** (Obra–Versão) e **TEM\_EPISÓDIO** (Obra–Episódio).
* Adicionada ao diagrama uma legenda da notação.

#### Descrição do ambiente

* "Filmes/Séries" substituído por "Obra" em todo o texto.
* O parágrafo **Equipe** foi reescrito como **Participação** (relacionamento
entre pessoa e obra, com categoria, trabalho, personagem e ordem); removidos
"idEquipe" e "podendo haver mais de um" trabalho.
* **Versão:** agora identificada pela obra e pelo código da região; removidos
"eTituloOriginal" e "ordem".
* **Pessoa:** incluídas as obras pelas quais a pessoa é conhecida.
* Requisito funcional 2: "(equipe)" substituído por "(participação)".

#### Formatação

* Inclusão do número do grupo, da disciplina e do professor na capa; remoção do
título duplicado no sumário; correção do espaçamento irregular no texto
justificado; diagramas em páginas em paisagem, com fonte maior para leitura
sem zoom.
* Inclusão de observações sobre o modelo (seção 1.2) e das regras de mapeamento
ER → relacional (Parte 2).

### Alterações na Parte 2 (Projeto Lógico)

* **Esquema refeito a partir do DER corrigido:** EQUIPE e PESSOA\_has\_EQUIPE
substituídas pela tabela PARTICIPA, com PK (tconst, ordem), pois a mesma pessoa
pode aparecer mais de uma vez na mesma obra com categorias diferentes.
* **1FN:** os atributos multivalorados foram mapeados para tabelas próprias,
OBRA\_GENERO (tconst, genero) e PESSOA\_PROFISSAO (nconst, profissao).
* A coluna "obras" de PESSOA foi substituída pela tabela CONHECIDO\_POR (nconst, tconst).
* **VERSAO:** PK alterada de (tconst, ordem) para (tconst, regiao); removida
eTituloOriginal.
* **Renomeações:** FILMES/SERIES → OBRA; FILMES/SERIES\_tconst → tconst (VERSAO)
e tconstSerie (EPISODIO), pois nomes com "/" são inválidos em SQL.
* Incluída a tabela GRUPO (matricula, nome, turma), exigida na Fase 3.
* **Diagrama** refeito em crow's foot + IDEF1X, com três compartimentos (nome,
atributos obrigatórios e atributos opcionais) e legenda.
* **Dicionário de dados** reescrito em tabelas, com tipos do MySQL (VARCHAR,
SMALLINT UNSIGNED, INT UNSIGNED, DECIMAL(3,1), TINYINT(1)) no lugar de
STRING/BOOL, e descrição para todas as tabelas.
* **Restrições corrigidas:** removido o UNIQUE de titulo (títulos se repetem);
notaMedia, qtdVotos, genero, profissao e trabalho deixaram de ser NOT NULL onde
os dados possuem valores ausentes; PKs compostas das tabelas fracas e
associativas marcadas em todos os seus atributos; tamanhos dos VARCHAR
definidos a partir do maior valor encontrado nos dados.

### Parte 3 (Modelo Físico e Carga de Dados)

* Primeira versão: fonte de dados, problemas encontrados, transformações
realizadas e volume carregado.
* Scripts `criacao.sql` (DDL, com as chaves estrangeiras criadas após todas as
tabelas) e `carga.sql` (subconjunto de obras com pelo menos 25.000 votos),
testados em sequência em um servidor MySQL 8.4 limpo, sem erros.

## Fase 4

Nenhuma alteração realizada em relação às fases anteriores.

