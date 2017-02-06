ECL Definições

### **Spray**
Definição: Compartilhar um determinado arquivo e suas dimensões nos Clusters desejados
###**Transform**
Definição: Função que faz uma alteração e operações. Similar ao Update, porém ele trabalha apenas com a utilização de um Project ou ITERATE.
###**Project**
Definição: Project força a passagem de todos os registro dentro de seu TRANSFORM, ou seja, se trata de uma função que passará sempre por uma condição/regra (Por Ex: adicionar uma coluna informando quais compradores pagaram seu pedido ou não, conforme regra desenvolvida).
###**Iterate**
Definição: Conceito Run & Sum. Esta função passa por todos os registro e trabalha com comparação deles dentro do TRANSFORM. (Por Ex: a criação de um campo para soma de pedido de determinados clientes).
###**Rollup**
Similar ao Dedup, porém permite processamento com registros duplicados.
Definição: Similar ao ITERATE, porém o transform só acontece se uma condição for atendida. (Por Ex: De acordo com as compras de um determinado cliente, ele analisa se foram feitas pelo mesmo cliente (Analisando se trata-se do mesmo nome e sobrenome) e adiciona o campo de total de compras informando a soma de todos os pedidos para os clientes que possuírem MAIS de um pedido)
###**Join**
Definição: Atua sempre com comparação entre dois DATASETs (Tabelas). Dentro dele pode-se dizer como ele irá trabalhar ao encontrar resultados nessas comparações. (Por ex: se deve-se manter apenas os valores iguais, os valores da esquerda, os valores diferentes e etc).
###**Sort**
Similar ao Order By no SQL, responsável por ordenar os registros de acordo com os campos desejados.
###**Dedup**
Trata informações duplicadas, funciona como o DISTINCT no SQL
###**Denormalize**
Atua como o mesclar do Excel, onde informamos qual campo será o pai e quais campos serão os filhos, sendo assim, o output trará N linhas de registros filhos para cada registro pai.
Obs: No Denormalize, sempre será necessário descrever um Record para os registros PAI, um Record para os registros FILHO e um Record para o RESULTANTE (colunas do PAI + uma coluna que irá receber as colunas dos FILHOS).
###**Distribute**
Determina como uma carga ou um processamento deve ser executado, podendo dividir o mesmo entre os clusters disponíveis para melhorar o desempenho e melhorar a performance desta execução.
###**Normalize**
###**Function**
###**Module**
###Macro
###Table and Group
###Text Parsing
###Super File