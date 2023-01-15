# 1. Signifiers
Em termos de design de interfaces, os **_Signifirs_** são os complementos que completa as _**Affordances**_. A função dos _**Signifirs**_ é ajudar o utilizador em excutar tarefas, mesmo que o design seja facil de utilizar, tambem permite melhorar a _**Affordances**_ de uma determinada interface.

Existem multiplos cenarios para os _**Signifirs**_, mas na geralinidade das sitações, os _**Signifirs**_ ajudam as _**Affordances**_, por muito óbvio que seja de usar um design para uns utilizadores, para outros não e é ai que os _**Signifirs**_ entram como acessibilidade e clarificar intrefaces.

***

# 2.Utilizadores de uma plataforma de servidores dedicados publicos

Dada a seguinte plataforma que fornece servidores publicos de jogos. Esta plataforma tem um web page que lista todo os servidores publicos hospedados na plataforma, com _**CubeCoders AMP**_ como backend.

Ao nivel dos Utilizadores:

_**Utilizador Primário**_: Jogadores, são aqueles que atravez do jogo entrão no servidor e usufruem do seviço e tem acesso a lista de servidores para informações, como se ligar ao servidor e se estao ligados ou desligados ou em manutenção.

_**Utilizador Secundário**_: Gestores, são aqueles que atravez de uma web interface, gerem e configuram os servidores. Ou seja, ligar, desligar, reniciar, atualizar, gerir os ficherios do sistema.

_**Utilizador Terciário**_: Admistração, são aqueles que tem controle completo da plataforma de hostedagem(criar novas instancias, gerir gestores, configuração da plataforma e muito mais.) e tem controlo sobre o serviço, o servidor e rede que oferece este serviço.

> CubeCoders AMP é um software proprietário para hostedagem de servidores de jogos.

***


# Definção do projecto
Para o ambito da disciplina de Desnvolimento de Intrefaces, o projecto de design de uma intraface envolve 2 fases, o prototipo de baixa fidelidade e alta de fideliade. O meu objectivo é criar um interface para jogo, neste caso um FPS(First Person Shooter)

# Baixa fidelidade

## Main Menus
Utilizando o Figma como ferramenta para desenvolver os prototipo de de baixa de fidilidade, as imagens abaixo mostra o design realiazado:

![GameWireFrameV1-1](https://user-images.githubusercontent.com/55553435/211300042-a8010a24-397e-4df8-b048-e709f73c8258.png)

Main menu, na abretura do jogo pela primeira ou sem ficheiros de save game, este menu aparace, em permite o utlizador navegar pelas diferenes opções. 

![GameWireFrameV1-2](https://user-images.githubusercontent.com/55553435/211300075-ff07c078-6aa5-4a11-8f55-e52725f7fe40.png)

Main menu, na abretura do jogo quando existe ficheiros de save game que guardam o progresso do jogador, este menu aparace em permite o utlizador navegar pelas diferenes opções.


***

![GameWireFrameV1-3](https://user-images.githubusercontent.com/55553435/211300085-fe779924-79fa-4f38-9fd6-e3c314aaf812.png)

![GameWireFrameV1-4](https://user-images.githubusercontent.com/55553435/211300102-5044a163-82d6-4e83-8f30-9e8d0fff5f23.png)

Os 2 menus a cima, sao versões alternativas, como base em jogos retro.


***

![GameWireFrameV1-5](https://user-images.githubusercontent.com/55553435/211300111-bf96d0a1-7f44-4cf2-bb53-bc0c360c239d.png)

Menu de ficheiros save game, se a versão for a retro, este menu substitui o menu principal, se não é uma pop up window.

***

![GameWireFrameV1-6](https://user-images.githubusercontent.com/55553435/211300118-da8fc392-38d9-45bc-a4b5-e3818e45c6f1.png)

Menu de seleção de menus, se a versão for a retro, este menu substitui o menu principal, se não é uma pop up window.

***

![GameWireFrameV1-7](https://user-images.githubusercontent.com/55553435/211300130-4019c2dd-381a-4c0e-8a00-c4a8b22b5743.png)

Menu de definições do jogo, se a versão for a retro, este menu substitui o menu principal, se não é uma pop up window.

## In Game Menus
![GameWireFrameV1-8](https://user-images.githubusercontent.com/55553435/211300138-8d1def5d-cc8e-4915-a95d-6e96979a0958.png)

Interface do jogo com o seus elementos de UI

***
![GameWireFrameV1-9](https://user-images.githubusercontent.com/55553435/211304026-bda05d0d-9012-4534-a6b6-6266b20ff72d.png)

Pause Menu, que fica por cima do jogo
***

![GameWireFrameV1-10](https://user-images.githubusercontent.com/55553435/211304267-3b04d737-c1e3-423e-92d1-2ea468f5bc84.png)

Panel de estasticas do jogo
***

![GameWireFrameV1-11](https://user-images.githubusercontent.com/55553435/211304296-64a7e017-9aaa-4364-a127-0ff92dd2e6de.png)

Panel de Save Game
***

![GameWireFrameV1-12](https://user-images.githubusercontent.com/55553435/211304325-679f3d70-befa-4c0d-9e28-fca77bd5cd67.png)
Panel de definções de jogo 


# Alta de fideliade

## Main Menus

![Main Menu2](https://user-images.githubusercontent.com/55553435/212558785-81f985f0-6490-432f-a4b6-b2aa353cec1f.png)

***

![Main Menu Load3](https://user-images.githubusercontent.com/55553435/212558818-e51feebe-a4d2-4fdc-842a-fcdc39659051.png)

***

![Main Menu Map5](https://user-images.githubusercontent.com/55553435/212558823-e08d7190-10d6-4411-ab5a-44a6ff0ff8aa.png)

***

![Main Menu Settings7](https://user-images.githubusercontent.com/55553435/212559974-63d847a6-4df2-41a7-aadb-be1fac742b04.png)

***
![Main Menu W Continue1](https://user-images.githubusercontent.com/55553435/212560211-fac5dfbe-b2e2-426d-a9fb-79063f3cbe64.png)

***
![Main Menu W Load3](https://user-images.githubusercontent.com/55553435/212560214-489eb263-aba5-450e-b25a-c9c8640c1250.png)

***

![Main Menu W Map4](https://user-images.githubusercontent.com/55553435/212560550-0c4fb6ca-4d90-4168-9837-269e5562ca05.png)

***
![Main Menu W Settings6](https://user-images.githubusercontent.com/55553435/212561394-af795253-adc0-4dd0-8cd7-1293d58df258.png)

***

## In Game
![Game9](https://user-images.githubusercontent.com/55553435/212561470-c60439ad-b91b-4bfb-9014-d176d03234a9.png)

***
![Game Pause10](https://user-images.githubusercontent.com/55553435/212561479-eb9f3db0-8a34-4faf-8f95-84736558ea7d.png)

***

![Game Pause Stats11](https://user-images.githubusercontent.com/55553435/212561488-ed0aa853-acd8-4d21-b507-6f833f65ef79.png)

***
![Game Pause Load13](https://user-images.githubusercontent.com/55553435/212561535-8010bfb7-2b49-4046-89b2-f056b25388fe.png)

***

![Game Pause Load12](https://user-images.githubusercontent.com/55553435/212561540-d7a9a107-5bf3-4aed-ad7d-2a0c5da8e4ed.png)

***
![Game Pause Settings14](https://user-images.githubusercontent.com/55553435/212561548-3d3a842a-bc12-4231-8f8b-cd38e5433926.png)


***
## Links

Figma Flow: https://www.figma.com/proto/sTnabDg90D2uy9aCFW284f/GameWireFrameV1High?embed_host=share&kind=&node-id=9%3A81&page-id=0%3A1&scaling=contain&show-proto-sidebar=1&starting-point-node-id=9%3A81&viewport=494%2C564%2C0.18

Assets Used Source: https://game-icons.net/