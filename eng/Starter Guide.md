![menu](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/menu.png?raw=true)
When you open the program to get started, you will need at least one image in **PNG, WEBP, or GIF**. To create your model, simply click the create button and select the images. If you name the images **`Silence`** or **`Talking`**, YAPS will automatically configure them to switch correctly between speaking and not speaking. For other expressions to be set up automatically, use the standard naming convention **`<expression_name>_Talking`** and **`<expression_name>_Silence`**, this ensures everything is properly configured when you load the scene.
![scene](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/scene.png?raw=true)

When the scene loads, this is the screen where you can continue configuring your model. The first option is the model configuration, in this tab you can adjust the model's position, tweak the effects that play when changing expressions, and set up shortcuts for switching expressions.
![model.png](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/model.png?raw=true)

The second icon on the bar is where you can edit each expression, add a new one, or adjust the transition timing and frame rate (if using a GifTuber). To add an expression manually, both images must share the same name, you can then assign the open mouth image to the Talking state and the closed mouth image to the Silence state. There is also an option to override a state for example, if you have an expression assigned only to Silence, you can set it to override Talking so that the image doesn't change when you talk while that expression is active, if this option is disabled and there is no specific expression for the Talking state, the program will attempt to use the default image.
![expressions](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/expressions.png?raw=true)

The third icon is where the assets or items you import into the program are located, simply drag an image or GIF into the YAPS window, and the asset will be created in your scene.
![assets](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/assets.png?raw=true)

And finally, the third icon is the settings tab, where you can change the window size or the program's FPS limit, configure your microphone, and connect to Twitch.
![settings](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/settings.png?raw=true)

### Backup or Distribution
The program directory contains a folder named **`model`**, where all models are stored along with their respective scene items. To back up or share a model, simply zip or copy its folder and save it wherever you prefer, when restoring or importing a pre-configured model, just place its folder inside the **`model`** folder.

## Performance
How resource intensive YAPS becomes depends on the complexity of your scene such as the number of expressions, the frame count for each expression, the number of active items or assets and the resolution of those images. The [[Creating PNG Or Assets]] page offers recommendations for keeping the model and scene as lightweight as possible. You can enable the performance overlay to see the scene's resource load, and you can also activate texture compression, this reduces VRAM (GPU memory) usage but may slightly increase CPU usage, depending on your PC.