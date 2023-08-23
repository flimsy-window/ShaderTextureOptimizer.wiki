# Setup
1. Move "shader_texture_optimizer/" directory to your project's "addons/" directory
> If you don't have an addons directory, copy "addons/shader_texture_optimizer/" to "res://"

2. In _Project Settings_, refresh plugins and enable _ShaderTextureOptimizer_
> The plugin defaults to being in the Left Bottom-Right dock, next to the FileSystem tab.
> If the tab isn't visible check, check if there is a little arrow next to FileSystem tab, it can be sneaky. 
> > If still not there, open "_plugin.gd_", and change **DOCK_SLOT_LEFT_BR** to **DOCK_SLOT_LEFT_UL** and reload project.

***


# How to Use
1. Set texture size
> Checking the toggle next to size allows output texture to dynamically scale to largest mask input dimensions.

2. Drag desired masks to color channel.
> (R-Click color channel button to remove texture)

3. Set filename, if not set defaults to total milliseconds engine has been open
> If not set, defaults to total milliseconds engine has been open

4. Generate! (you know you've wanted to press it)
> All output is saved to "res://"

5. Drag new texture into shader and change accordingly