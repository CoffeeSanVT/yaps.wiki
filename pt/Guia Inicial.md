![menu](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/menu.png?raw=true)
Quando abrir o programa para começar a usar vc vai precisar de no mínimo uma imagem sendo ela **PNG, WEBP ou Gif**, pra criar o seu modelo só clicar no botão de criar e seleciona as imagens. Se nomear as imagens como **`Silence` ou `Talking`** o YAPS vai configurar automaticamente para usar as imagens certas quando estiver falando ou parar de falar, se tiver outras excreções para pegar a configuração automática dever padrão  **`<nome da expressão>_Talking`  `<nome da expressão>_Silence`** que quando entrar na cena vai estar tudo configurando
![scene](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/scene.png?raw=true)

Quando carregar a cena essa e a tela que pode continuar configurando seu modelo, a primeira opção e a configuração do modelo nessa aba e onde pode mexer na posição do  modelo, mexer nos efeitos de quando troca de expressão, e configurar os atalhos para trocar as expressões.
![model.png](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/model.png?raw=true)

O segundo ícone na barra e onde pode editar cada expressão, adicionar uma nova ou mexer no tempo de transição entre cada expressão e o frame rate delas se tiver usando um GifTuber. Para adicionar Manualmente uma expressão precisa que as 2 imagens tenha o mesmo nome, então pode adicionar a imagem de boca aberta no Falando e a de boca fechada no Silencio. Também tem a opção de sobrescrever um estado por exemplo, Tenho uma expressão que esta só no Silencio posso marcar para sobrescrever o Falando então quando essa expressão estiver ativa quando eu falar não vai trocar a imagem, se essa opção estiver desligada e não tiver a expressão no falado o programa vai tentar usar a imagem padrão.
![expressions](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/expressions.png?raw=true)

O Terceiro ícone e onde fica os assets/itens que você importar para dentro do programa para isso e só arrastar uma imagem ou gif para a janela do YAPS que o asset vai ser criando na sua cena
![assets](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/assets.png?raw=true)

E por ultimo e a aba de configurações onde pode trocar o tamanho da janela ou o limite de FPS do programa, configurar o seu microfone e fazer a conexão com a twitch
![settings](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/settings.png?raw=true)

### Backup ou Distribuição 
Na pasta do programa tem uma pasta com nome de **`model`** todos os modelos ficam lá junto com os itens da cena de cada uma para fazer o seu backup ou enviar o modelo para alguém só precisa zipar ou copiar a pasta dele e salvar onde achar melhor, quando for restaurar ou importar um modelo ja configurando so colocar a pasta dele dentro da **`model`**

## Performance
O qual pesado o YAPS pode ficar vai depender do qual complexo e a sua cena como quantidade de expressões, quantos frames cada expressão tem, quantos itens/assets tem ativo e a resolução de cada uma dessas imagens, na pagina [[Criando PNG Ou Assets]] tem algumas recomendações para deixar o modelo e sua cena o mais leve possível, pode ativar o overlay de performance para ter uma de como esta o peso da cena, também pode ativar a compressão de texturas que vai diminuir o uso de VRAM(memoria da GPU) mas pode aumentar um pouco o uso do processador dependendo do seu PC