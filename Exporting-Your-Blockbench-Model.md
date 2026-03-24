Exporting Your Blockbench Model

If you don't haev a Blockbench File you can download a example file [here]().
If you would like to create your own model, follow [this tutorial]()
1. Open your model in **Blockbench**.
2. Go to **File → Export → Export Java Model**.
3. Save the model JSON into `assets/minecraft/models/item/`.
4. Save the corresponding PNG texture into `assets/minecraft/textures/item/`.
### GIF PLACEHOLDER
> Make sure the texture filename matches what your model JSON references.


When you export your model from Blockbench, it already knows which texture to use. The **only thing you need to do** is make sure the PNG texture is saved in:

```
assets/minecraft/textures/item/
```

- The model JSON will automatically reference this texture.  
- No manual editing of the JSON is required at this stage.



[**Proceed to Testing Your Pack →**](https://github.com/PacksIndex/PacksIndex/wiki/Testing-Your-Pack) <br>
[**← Creating the pack.mcmeta File**](https://github.com/PacksIndex/PacksIndex/wiki/Creating-the-pack.mcmeta-File)