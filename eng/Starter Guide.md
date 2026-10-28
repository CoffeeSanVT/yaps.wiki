## Preparing TheImages
Before you start using YAPS, it is important to organize your images so that the program can configure everything automatically. To do this, the image filenames must follow this pattern `<Expression Name>_<talking or silence>`. You should use **talking** for the image with the mouth open and **silence** for the image with the mouth closed. For images representing the default state, you simply use **talking** or **silence** on their own in the filename; it would look something like this
```
Model Imagens/
├── talking.png              # Required
├── silence.png              # Required
├── happy_talking.png        
├── happy_silence.png        
├── sleepy.png              
└── ...
```
>[!NOTE]
>YAPS supports the following formats: **png, apng, webp, webm, and gif**

YAPS organizes emotions in this way if an image is not assigned to a specific emotion, it automatically defaults to **silence**. In the example below, if you activate the **sleepy** emotion and speak into the microphone, the image that will appear is the default talking image that is, **talking.png**. You can adjust the expression settings if you would like to prevent this from happening
```
Talking/
├── default   # talking.png
└── happy     # happy_talking.png

Silence/
├── default   # silence.png
├── happy     # happy_silence.png
└── sleepy    # sleepy.png
```

If you have an image of eyes closing and want to use it to create a blinking animation, simply add `_close_eyes` or `_blink` to the end of the filename for example, `sad_silence_close_eyes.png`. The format should be: `<Expression Name>_<talking or silence>_<close_eyes or blink>`
>[!TIP]
>If you need to make your model as lightweight as possible whether for yourself or for a client take a look at the [Model Optimization](https://github.com/CoffeeSanVT/YAPS/wiki/Model-Optimization) page for recommendations on image resolution and the maximum number of frames for animations

## Using YAPS
![menu](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/menu.png?raw=true)
When you open the program, simply click Create to set up your model. Then, select your images if you have followed the [previously mentioned structure](https://github.com/CoffeeSanVT/YAPS/wiki/Starter-Guide#preparing-theimages), YAPS will automatically configure your model, leaving you only to set up your shortcuts or triggers

Your model will now appear on the screen within your scene, on the bottom of the screen, you will find a bar containing each panel you can configure your model
![scene](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/scene.png?raw=true)

The first icon contains the general settings for your model. Here, you can adjust its position on the screen, create preset positions, configure shortcuts for each expression, and more.
![model](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/model.png?raw=true)

The second icon is used to configure each expression and animation for your model. As mentioned earlier, if you want a specific expression to override the talking or silence state, this is where you can set that up. You can also adjust the animation speed or the transition speed between different expressions.
![expressions](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/expressions.png?raw=true)

The third icon is where you can configure the assets such as images or gifs that you import into YAPS. To import an item, simply drag and drop it into the program this will create an object in your scene. You can click and drag the item to change its position, and use your mouse scroll wheel to increase or decrease its size. In the panel for each individual item, you can also adjust these settings, as well as configure shortcuts to trigger the item and set how long it remains on screen
![assets](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/assets.png?raw=true)

Lastly, there is the settings panel, where you can change the program's resolution, configure your microphone, adjust the FPS limit, and more
![settings](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/settings.png?raw=true)

>[!TIP]
>I recommend keeping the resolution at 1280x720 the default setting as it will be less demanding on your graphics card; however, feel free to increase it if you find it necessary

## Exporting a Model
If you need to share a finished model with someone or back up your own, look in the YAPS directory for a folder named **models**. Inside, you will find the files for each individual model. Simply zip the folder for the model you wish to save or share. To load a model, extract the zip file into the **models** folder while the program is closed