# Construindo Containers Docker

Se você não possui o código fonte e deseja apenas gerar os containers Docker, baixe um zip do projeto em https://github.com/ifto-palmas/aglomerou/archive/master.zip e descompacte o arquivo.

## Construindo Container para o Backend Node.js

1. Abra um terminal no diretório backend, dentro do diretório onde descompactou o projeto.
2. Execute `./docker.sh build`

## Construindo Container para o Banco de Dados do Backedn

1. Abra um terminal no diretório db, dentro do diretório onde descompactou o projeto.
2. Crie um arquivo `.env.production` baseado no `.env` do seu ambiente de desenvolvimento.
3. Execute `./docker.sh build`


