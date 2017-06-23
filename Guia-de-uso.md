## Histórico de Versão

Versão | Autor | Descrição | Data da modificação
------- | ------ | ------------ | -----------------
v0.1 | Marcelo Martins | Documento criado | 20/06
v0.2 | Leonardo Sagmeister, Lucas Amoêdo, Flávio Costa, João Paulo, Antonio Carvalho, Adailson Santos, Marcelo Martins | Execução | 22/06


# Utilização do Framework
A utilização do sistema será através da criação de classes relacionadas aos hotspots do nosso framework, sendo essas a criação de cenários e itens.

## Execução
A execução da aplicação acontece através da classe GamePlay. Para utilizar o framework, esta classe deve ser instanciada uma vez, e então, seu método setScenario deve ser acionado. Este método deve receber como parâmetro de entrada o cenário inicial desejado para o jogo em questão. Após isto, basta acionar o método startGame da classe GamePlay.

## Criação de Itens
Neste framework, certas cenas podem ser trancadas de forma que, para acessá-las, o jogador deve primeiro encontrar um item chave. Para isto, as cenas possuem um método chamado unlockingItem. Para trancar a cena, basta especificar seu item chave neste método, por meio de seu índice na classe ItemCollection.  
  
Um item pode ser criado instanciando a classe Item, fornecendo como parâmetro um identificador (int), o nome do item (String) e sua descrição (String). Após criado, o item deve ser adicionado à ItemCollection. Para isto, basta acionar o método registerItem desta classe, fornecendo o novo item como parâmetro.  
  



## Criação de Cenários
Para criar um cenário, deve-se criar uma classe que extenda a classe abstrata Location. Esta classe, que corresponderá ao novo cenário, será criada com os seguintes métodos a serem sobrescritos:
* showDescription;
* northLocation;
* southLocation;
* eastLocation;
* westLocation;
* unlockingItem;
* ^^^^tudo mentira

## Adicionar Item a um Cenário  
As classes de cenário possuem um construtor responsável por atrelar um item às mesmas. Para isto, basta fornecer um item como parâmetro na criação de um novo cenário.

## Bloquear um Cenário

## Mover-se entre cenários

## Finalizar o Jogo