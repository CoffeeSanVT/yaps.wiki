Quando abrir o YAPS para criar seu modelo só precisar clicar no botão de criar e selecionar suas imagens
![menu](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/menu.png?raw=true)

Depois disso vai entrar na tela de criação, aqui e onde pode criar suas expressões e falar qual imagem cada uma vai usar, essas imagens podem ser **Gifs, APNG ou webp**
![scene](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/create-model.png?raw=true)

No exemplo acima eu nomeei cada imagem com base na expressão que representa e o estado dessa emoção, fazendo isso quando chega na tela de criação o programa já cria suas expressões e configura as imagens dela automaticamente vc só precisa conferir se esta tudo certo, para fazer o setup automático tem q seguir essa regra no nome dos arquivos **`<Nome Da Expressão>_<talking ou silence>`**  para a expressões e para as imagens neutras deve usar nome `talking` para a imagem de boca aberta e `sielence` para a imagem de boca fechada

>[!TIP]
>Se precisar deixar seu modelo o mais leve possível ou para você ou um cliente de uma olhada na pagina [Optimização Do Seu Modelo](https://github.com/CoffeeSanVT/YAPS/wiki/Guia-Inicial#preparando-as-imagens) para ter recomendações de resolução para suas imagens e máximo de frames para animações

## Usando O YAPS
Agora o seu modelo vai parecer na tela dentro da sua cena na parte inferior da tela tem a barra com cada menu do programa.
![scene](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/scene.png?raw=true)

No primeiro ícone e onde fica a configuração geral do seu modelo e aqui pode pode mexer na posição dele na tela, criar posições predefinidas, configurar o atalho para cada expressão e mais algumas coisas 
![model](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/model.png?raw=true)

O segundo ícone serve para configurar cada expressão e animação do seu modelo, como havia falando antes se quiser que alguma expressão sobrescreva o a imagem de falando ou de silencio e aqui onde pode fazer isso, e também pode alterar a velocidade da animação ou alterar a velocidade de transição entre as expressões
![expressions](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/expressions.png?raw=true)

Agora o terceiro ícone e onde pode configurar os assets, imagens ou gifs que importar pro YAPS, para importar algo só precisar arrastar para dentro do programa que vai criar um item na sua cena pode clicar e arrastar ele para alterar a posição e usar o scroll do mouse para aumentar ou diminuir o tamanho, no painel de cada item também pode mexer nessas opções e configurar atalhos para ativar ele e quanto tempo ele fica na tela
![assets](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/assets.png?raw=true)

Por ultimo e o painel de configurações onde pode trocar a resolução do programa, configurar o seu microfone alterar o limite de FPS dentre outras coisas
![settings](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/settings.png?raw=true)

>[!TIP]
>Recomendo deixar a resolução em 1280x720 que e a resolução padrão, por que vai puxar menos da sua placa de vídeo mas fique a vontade para aumentar caso ache necessário  

## Exportando Modelo
Se precisar passar um modelo pronto para alguém ou fazer backup do seu na pasta do YAPS existe a uma pasta chamada **models** dentro dela vai ter os arquivos de cada modelo só precisa zipar a pasta do modelo quer você quer e salvar em algum lugar ou enviar para alguém e para carregar o modelo e só extrair o zip dentro da pasta **models** com o programa fechado