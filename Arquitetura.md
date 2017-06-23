## Version History

Version | Author | Modification | Modification Date
------- | ------ | ------------ | -----------------
v0.1 | João Paulo | Documento criado | 01/06
v0.2 | Leonardo Sagmeister | Documento traduzido | 19/06
v0.3 | Adailson Santos | Diagrama de Pacotes | 22/06
v0.4 | Flávio Costa | Revisão, Diagrama de Pacotes| 22/06
v0.4 | Adailson Santos | Diagrama de Classe Atualizado| 22/06

## 1. Introdução  

### 1.1 Propósito

Este documento descreve a arquitetura geral do framework. Sua intenção é guiar os desenvolvedores durante a implementação do framework e situar os stakeholders quanto a arquitetura do sistema.

### 1.2 Escopo

Este documento descreve o sistema Textbased RPG Maker, em um ponto de vista arquitetural. Ele demonstra os diagramas de Casos de Uso e de Classes da aplicação, assim como a Visão Lógica.

## 2. Visão Lógica

### 2.1 Versão 1

![Diagrama de Classes](http://i.imgur.com/lyfqb8O.png)
A imagem também pode ser encontrada em: [Diagrama de Classes](http://i.imgur.com/lyfqb8O.png) 

As áreas vermelhas são os _hotspots_ do _framework_, e os azuis são os freezespots. Esta é uma visão embrionária do _framework_. O ponto de entrada é implementação de cenários (_Scenario_), mas os hotspots podem ser alterados para adequar-se às escolhas do usuário.

### 2.2 Versão 2
![Diagrama de Classes Atual](https://uploaddeimagens.com.br/images/000/961/399/original/TBRpgClassDiagram_%281%29.jpg?1498193187)
[Clique aqui para visualizar imagem toda](https://uploaddeimagens.com.br/images/000/961/399/original/TBRpgClassDiagram_%281%29.jpg?1498193187)
## 3. Visão de Implementação
### 3.1 Versão 1
![diagrama-pacotes](https://uploaddeimagens.com.br/images/000/960/123/original/Diagrama_de_Pacote.jpg?1498155717)

O pacote "example" contém os exemplos de cenários que o futuro desenvolvedor poderá criar de acordo com seus objetivos.

### 3.2 Versão 2
![diagrama-pacotes2](http://i.imgur.com/U6lNuqB.png)

Novamente o pacote "example" contém os exemplos de cenários que o futuro desenvolvedor poderá criar de acordo com seus objetivos.