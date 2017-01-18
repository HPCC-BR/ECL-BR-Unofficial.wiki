Página de teste/exemplo (WIP)

##Sintaxe

###Básica:

    PROJECT(recordset, transform)

* recordset - A lista de registros a ser processada. Esta pode ser um DATASET in-line ou definido a partir de um arquivo.
* transform - A função TRANSFORM a ser executada em cada registro.

##Descrição

PROJECT executará a função _transform_ em cada registro existente no _recordset_ informado. A função informada deve aceitar no mínimo um parâmetro do mesmo tipo que o recordset informado.

Para referir-se ao recordset, pode-se usar a palavra-chave LEFT. Opcionalmente, a função pode receber um valor inteiro usando a palavra-chave COUNTER, que retorna o índice do registro atual; tal dado é útil para preenchimento de sequências, ou outras transformações relacionadas.