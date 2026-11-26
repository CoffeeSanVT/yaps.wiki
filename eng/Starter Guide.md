When you open YAPS to create your model, you just need to click the create button and select your images.
After that, you will enter the creation screen, where you can create your expressions and specify which image each one will use. These images can be **GIFs, APNG, or WebP**.
![scene](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/create-model.png?raw=true)

In the example above, I named each image based on the expression it represents and the state of that emotion. By doing this, when you reach the creation screen, the program automatically creates your expressions and configures their images. You just need to check if everything is correct. To do the automatic setup, you have to follow this rule in the file names: **`<Expression Name>_<talking or silence>`** for expressions, and for neutral images, you should use the name `talking` for the open mouth image and `silence` for the closed mouth image.

>[!TIP]
>If you need to make your model as lightweight as possible whether for yourself or for a client take a look at the [Model Optimization](https://github.com/CoffeeSanVT/YAPS/wiki/Model-Optimization) page for recommendations on image resolution and the maximum number of frames for animations

## Using YAPS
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