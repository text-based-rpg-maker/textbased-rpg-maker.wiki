## Histórico de Versão

Versão | Autor | Descrição | Data da modificação
------- | ------ | ------------ | -----------------
v0.1 | Marcelo Martins | Documento criado | 20/06
v0.2 | Leonardo Sagmeister, Lucas Amoêdo, Flávio Costa, João Paulo, Antonio Carvalho, Adailson Santos, Marcelo Martins | Execução | 22/06


# Utilização do Framework
A utilização do sistema será através da criação de classes relacionadas aos hotspots do nosso framework, sendo essas a criação de cenários e itens.

## Execução
A execução da aplicação acontece através da classe GamePlay. Para utilizar o framework, esta classe deve ser instanciada uma vez, e então, seu método setScenario deve ser acionado. Este método deve receber como parâmetro de entrada o cenário inicial desejado para o jogo em questão. Após isto, basta acionar o método startGame da classe GamePlay.

```
public class MainClass {

	public static void main(String[] args) {
		Item chave = new Item(1, "Chave do castelo", "Uma chave velha para o castelo.");
		ItemCollection.registerItem(chave);
		Scenario scenario = new Scenario(new Swamp(chave));
		GamePlay gamePlay = new GamePlay();
		gamePlay.setScenario(scenario);
		gamePlay.startGame();
	}

}
```

## Criação de Itens 
Um item pode ser criado instanciando a classe Item, fornecendo como parâmetro um identificador (int), o nome do item (String) e sua descrição (String). Após criado, o item deve ser adicionado à ItemCollection. Para isto, basta acionar o método registerItem desta classe, fornecendo o novo item como parâmetro.  

```
Item chave = new Item(1, "Chave do castelo", "Uma chave velha para o castelo.");
		ItemCollection.registerItem(chave);
```

## Criação de Cenários
Para criar um cenário, deve-se criar uma classe que extenda a classe abstrata Location. 
```
public class Castle extends Location {
```  

Esta classe, que corresponderá ao novo cenário, será criada com os seguintes métodos a serem sobrescritos:  
* showDescription: Neste método, deve ser inserida a descrição do cenário.
* northLocation: Neste método é definido o cenário ao norte.
* southLocation: Neste método é definido o cenário ao sul.
* eastLocation: Neste método é definido o cenário ao leste.
* westLocation: Neste método é definido o cenário ao oeste.
* unlockingItem: Neste método deve ser especificado o item chave do cenario.
* optionNorth: Neste método deve ser inserida uma descrição breve do cenário ao norte.
* optionSouth: Neste método deve ser inserida uma descrição breve do cenário ao sul.
* optionEast: Neste método deve ser inserida uma descrição breve do cenário ao leste.
* optionWest: Neste método deve ser inserida uma descrição breve do cenário ao oeste.
* noItemMessage: Neste método deve ser definida a mensagem a ser apresentada caso nenhum item seja encontrado no cenário.
* cannotMove: Neste método deve ser definida a mensagem a ser apresentada caso determinado movimento não possa ser realizado.
* movingScenario: Neste método deve ser definida a mensagem a ser apresentada durante a movimentação entre cenários.
* endingMessage: Neste método deve ser definida a mensagem a ser apresentada durante o encerramento do jogo.

O cenário inicial e seu item, caso haja, devem ser criados no método main.  

## Adicionar Item a um Cenário  
As classes de cenário devem possuir um construtor responsável por atrelar um item às mesmas. Para isto, basta fornecer um item como parâmetro na criação de um novo cenário.

```
public Swamp(Item item) {
		super(item);
	}
```

Para adicionar o item ao cenário inicial, é necessário que o cenário seja instanciado da seguinte forma:
```
Scenario scenario = new Scenario(new Swamp(chave));
```

Para demais cenários, o item é adicionado quando os mesmos são instanciados. A implementação é a seguinte:

```
public Location southLocation() {
		// TODO Auto-generated method stub
		return new Swamp(ItemCollection.getItemById(1));
	}
```

## Bloquear um Cenário
Neste framework, certas cenas podem ser trancadas de forma que, para acessá-las, o jogador deve primeiro encontrar um item chave. Para isto, as cenas possuem um método chamado unlockingItem. Para trancar a cena, basta especificar seu item chave neste método, por meio de seu índice na classe ItemCollection. 

```
@Override  
	public Item unlockingItem() {  
		return ItemCollection.getItemById(1);  
	}
```

## Mover-se entre cenários
As classes de cenário possuem métodos de movimentação (northLocation, southLocation, eastLocation, westLocation). Para definir os cenários que podem ser acessados a partir destes métodos, basta instanciar o próximo cenário como retorno do método da direção correspondente.

```
public Location southLocation() {
		// TODO Auto-generated method stub
		return new Swamp(ItemCollection.getItemById(1));
	}
```
Para movimentações a cenários que não possuem item, o mesmo é criado sem nenhum parâmetro:

```
public Location southLocation() {
		// TODO Auto-generated method stub
		return new Swamp();
	}
```

## Finalizar o Jogo
Para definir um cenário como fim do jogo, basta adicionar o método setEndGame da classe GamePlay ao final do método showDescription do cenário. Desta forma, ao chegar neste cenário, o jogo será finalizado após apresentar sua descrição.

```
public void showDescription() {
		System.out.println("O Palácio da Sina");
		System.out.println("Um luxuoso e gigantesco castelo se ergue"
				+ "\nno horizonte. Possui torres brancas, vitrais coloridos, portas duplas"
				+ "\nimensas e altas muralhas.");
		GamePlay.setEndGame(true);
	}
```