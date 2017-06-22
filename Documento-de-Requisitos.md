## Histórico de versão

Versão | Autor | Modificação | Data da modificação
------- | ------ | ------------ | -----------------
v0.1 | Flávio Costa | Documento criado, Introdução, Elicitação, Descrição dos Requisitos Funcionais | 18/06
v0.2 | João Paulo | Edição do documento | 22/06

## 1. Introdução
Este documento demonstra os requisitos elicitados, em linguagem natural, visando os aspectos mais aparentes deste projeto com um contexto real de um _Text Based RPG_, sendo estes as funcionalidades que este _framework_ irá oferecer ao seu utilizador.

## 2. Elicitação
A técnica utilizada para a elicitação de requisitos foi o **brainstorm**. O time, aqui definido também como _stakeholders_ tem conhecimento sobre o tema do _framework_. O **brainstorm** foi realizado de forma que os stakeholders cederam ideias e essas ideias foram polidas e melhoradas para se transformar em algo plausível de ser desenvolvido. Nestas várias reuniões onde esta técnica esteve presente foram identificados os seguintes pontos iniciais:
* O _framework_ ajudará implementar um jogo _text-based-rpg_;
* O personagem teria vários atributos;
* O personagem batalharia com inimigos;
* O personagem usaria itens para melhorar sua performance;
* O jogo a ser implementado seria em turnos;

Após a especificação durante os pontos de controle 1 e 2 o escopo do projeto foi reconfigurado e os requisitos a serem implementados mudaram:

* O _framework_ auxiliará na criação de um _text-based-rpg_;
* O jogo se baseará em cenários;
* Nos cenários podem haver itens ou não;
* É necessário pegar itens para desbloquear cenários específicos;
* Algum cenário será o fim do jogo;


## 3. Descrição dos Requisitos Funcionais
|  ID   | Nome  | Descrição  |
|---|---|---|
| RF01  | Criar cenário | O _framework_ deve permitir a adição de cenários  | 
| RF03  | Criar item  |   O _framework_ deve permitir a adição de itens  |
| RF02  | Vincular item ao cenário  |  O _framework_ deve permitir o vinculo de um item à um cenário |
| RF04  | Remover item do cenário |   O _framework_ deve permitir a remoção de item do cenário |
| RF04  | Adicionar item ao inventário |   O _framework_ deve permitir a adição de itens ao inventário |
| RF04  | Bloquear cenário |   O _framework_ deve permitir o bloqueio de cenários |
| RF04  | Desbloquear cenário com item |   O _framework_ deve permitir a remoção de bloqueio mediante item no inventário |
| RF04  | Mostrar informações do cenário |   O _framework_ deve permitir a edição e visualização das informações dos cenários |
| RF05  | Finalizar o jogo  |  O _framework_ deve permitir a finalização do jogo |


