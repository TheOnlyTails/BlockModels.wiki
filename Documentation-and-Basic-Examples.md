Here's some example code and explanations on how to use BlockModels effectively.

## Models and Model Builders

The two most basic functions in BlockModels are `model` and `modelBuilder`.  
To start using them, let's create a variant builder:

```kt
getVariantBuilder(Blocks.EXAMPLE_BLOCK).forAllStates {
    model(Blocks.EXAMPLE_BLOCK) { /* ... */ }
}
```

In this example, we've fetched the variant builder for our `EXAMPLE_BLOCK`, and then called `forAllStates` to supply a model for all our possible `BlockState`s.  
Now, we create a new block model, and set the name of the generated file to be the same as our `EXAMPLE_BLOCK`'s ID.  
If you want to configure the generated blockstates file after that, simply call `modelBuilder` instead, then `invoke` it, like so:

```kt
getVariantBuilder(Blocks.EXAMPLE_BLOCK).forAllStates {
    modelBuilder(Blocks.EXAMPLE_BLOCK) { 
        /* model config */ 
    }() {
        /* blockstates config */
    }
}
```

_From now on, all examples in this page will be written inside the `model` code block, unless specified otherwise._

## Parent, Ambient Occlusion, and Textures

if you want to add a parent model, toggle ambient occlusion, or add texture keys to your model, simply call the relevant functions:
```kt
parent(existingFileHelper) { "torch" } // this requires the file helper to find the parent model.
parent { model { /* ... */ } } // you can also use a custom model.
ambientOcclusion(false)
texture("torch_key" to blockTexture(Blocks.TORCH)) // you can use Pair here instead of 2 parameters.
```

## Elements

Elements are the boxes that form the block's model.  
To create an element, you simply call the `element` function:

```kt
element {
    // ...
}
```

There are multiple configuration functions relating to elements:
- `start` and `finish`: These functions set the bounding box of the element, at the origin point (`start`) and stop point (`finish`).
- `rotation`: This method allows you to configure the rotation of an element. Just set the rotation angle and axis, which point to rotate around (`origin`), and whether to `rescale` the faces along the whole block.
- `shade`: Toggles shadow rendering on this element (defaults to `true`).
- `faces` or `allFaces`: Creates the 6 different faces (north, east, south, west, up, down) of the element. More info in the next section.

## Faces
When you call `faces` or `allFaces`, you're supplied with a `Direction` and a `FaceBuilder`.  
In BlockModels, this is how you create the faces:

```kt
allFaces { dir, faceBuilder -> // I prefer to use allFaces, since it doesn't rely on pre-existing faces
    faceBuilder { // under the hood, the invoke operator is called with a config block.
	texture("#slab") // sets the texture for this face.
        uvs(0f, 0f, 16f, 16f) // sets which parts of the texture to use for this face. format [x1, x2, y1, y2]
	cullface(dir) // if there is a full block to the direction of the cullface, the face will not be rendered.
        rotation(FaceRotation.UPSIDE_DOWN) // this rotates the face by 0, 90, 180, or 270 degrees.
        tintindex(0) // allows you to add a tint to the texture.
    }
}
```

---

Learn more about this in the Minecraft Wiki: https://minecraft.fandom.com/wiki/Model#Block_models






