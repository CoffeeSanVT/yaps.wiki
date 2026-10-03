To get your model into OBS, you have two options. You can use the [Spout 2](https://github.com/Off-World-Live/obs-spout2-plugin) plugin for OBS, simply enable Spout output in the YAPS settings and add the Spout source to your scene in OBS.
![settings](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/settings.png?raw=true)

The other option is to use Game Capture in OBS and enable transparency.
![obs_game_capture](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/obs_game_capture.png?raw=true)

### Linux
The Linux build does not support [Spout 2](https://github.com/Off-World-Live/obs-spout2-plugin), so you need to use [OBS VKCapture](https://github.com/nowrep/obs-vkcapture)which adds a game capture source to OBS and enable transparency.

Another option is to download the Windows build, run it using Proton, and use [Spout2PW](https://spout2pw.lina.yt/), which allows you to enable Spout within YAPS and capture in OBS