## Preparando As Imagens
Antes de começar a usar o YAPS e importante organizar suas imagens para o programa conseguir configurar tudo automaticamente, para isso o nome das imagens deve seguir esse padrão `<Nome Da Expressão>_<talking ou silence>`, vc vai colocar o **talking** no final para a imagem de boca aberta e**silence** na imagem de boca fechada. Para as imagens que são o estado padrão você precisar usar **talking** e **silence** sozinhos no nome do arquivo ficaria algo assim
```
Imagens do modelo/
├── talking.png              # Falando (obrigatório)
├── silence.png              # Calado (obrigatório)
├── happy_talking.png        
├── happy_silence.png        
├── sleepy.png              
└── ...
```
>[!NOTE]
>O YAPS tem suporte para esses formatos **png, apng, webp, webm e gif**

o YAPS organiza as emoções dessa forma, se uma imagem não tiver ela vai automaticamente para o **silence**. No exemplo abaixo se você ativar a emoção **sleepy** e falar algo no microfone a imagem que vai aparecer e a padrão do falando ou seja a **talking.png** na configuração da expressão pode marcar para isso não acontece caso queira
```
Falando/
├── default   # talking.png
└── happy     # happy_talking.png

Silencio/
├── default   # silence.png
├── happy     # happy_silence.png
└── sleepy    # sleepy.png
```

Se você tem uma imagem de olho fechando e quer usar pra ter uma animação de piscar só precisar adicionar no final do nome do arquivo `_close_eyes` ou `_blink` ficaria algo assim o nome do arquivo `sad_silence_close_eyes.png` então fica como `<Nome da Expressão>_<talking ou silence>_<close_eyes ou blink>`
>[!TIP]
>Se precisar deixar seu modelo o mais leve possível ou para você ou um cliente de uma olhada na pagina [Optimização Do Seu Modelo](https://github.com/CoffeeSanVT/YAPS/wiki/Optimiza%C3%A7%C3%A3o-Do-Seu-Modelo) para ter recomendações de resolução para suas imagens e máximo de frames para animações

## Usando O YAPS
![menu](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/menu.png?raw=true)
Quando abrir o programa so vai precisar clicar em create para criar o seu modelo depois selecione suas imagens e se seguiu a [estrutura falada antes](https://github.com/CoffeeSanVT/YAPS/wiki/Optimiza%C3%A7%C3%A3o-Do-Seu-Modelo) o YAPS vai configurar seu modelo automaticamente e você só vai precisar configurar seus atalhos ou resgates.

Agora o seu modelo vai parecer na tela dentro da sua cena na parte inferior da tela tem a barra com cada menu do programa.
![scene](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/scene.png?raw=true)

No primeiro ícone e onde fica a configuração geral do seu modelo e aqui pode pode mexer na posição dele na tela, criar posições predefinidas, configurar o atalho para cada expressão e mais algumas coisas 
![model](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/model.png?raw=true)

O segundo ícone server para configurar cada expressão e animação do seu modelo, como havia falando antes se quiser que alguma expressão sobrescreva o a imagem de falando ou de silencio e aqui onde pode fazer isso, e também pode alterar a velocidade da animação ou alterar a velocidade de transição entre as expressões
![expressions](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/expressions.png?raw=true)

Agora o terceiro ícone e onde pode configurar os assets, imagens ou gifs que importar pro YAPS, para importar algo só precisar arrastar para dentro do programa que vai criar um item na sua cena pode clicar e arrastar ele para alterar a posição e usar o scroll do mouse para aumentar ou diminuir o tamanho, no painel de cada item também pode mexer nessas opções e configurar atalhos para ativar ele e quanto tempo ele fica na tela
![assets](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/assets.png?raw=true)

Por ultimo e o painel de configurações onde pode trocar a resolução do programa, configurar o seu microfone alterar o limite de FPS dentre outras coisas
![settings](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/settings.png?raw=true)

>[!TIP]
>Recomendo deixar a resolução em 1280x720 que e a resolução padrão, por que vai puxar menos da sua placa de vídeo mas fique a vontade para aumentar caso ache necessário  

## Exportando Modelo
Se precisar passar um modelo pronto para alguém ou fazer backup do seu na pasta do YAPS existe a uma pasta chamada **models** dentro dela vai ter os arquivos de cada modelo só precisa zipar a pasta do modelo quer você quer e salvar em algum lugar ou enviar para alguém e para carregar o modelo e só extrair o zip dentro da pasta **models** com o programa fechado