# Getting Started

Slate is designed to be super simple.

```kt
val slate = slate()
slate.open(player)
```

This is all you need to create a slate! Admittedly, it won't be too interesting:

<img src="https://github.com/user-attachments/assets/6ebb19de-8274-44a4-bdac-0d3cbe862fd8" width=720>

# Title

You'll notice that your slate is completely blank so far, including any text. Fix this by adding a title!  
We will convert the `slate()` initialiser into a block function, and set the title from there.

```kt
val slate = slate {
    title = Text.literal("Hello, world!")
}
```

And now your slate has a title!

<img src="https://github.com/user-attachments/assets/45709c7f-0ece-4045-bf39-33f23c1ed619" width=720>

# Tiles

What is a custom screen without some items? We call each slot a "tile", all of which lie on a "tile grid". The tile grid can be accessed like such:

```kt
slate {
    tiles {
        //
    }
}
```

Let's add a tile on the 5th column of the 3rd row of the slate:

```kt
slate {
    tiles {
        this[4, 2] = tile(Items.STONE) // (x, y) coordinates are indexes
    }
}
```

> [!TIP]
> You can also access tiles on the grid by index, set hotbar slots, or clear the tile grid entirely, to name a few examples. See the `TileGrid` javadoc for everything that is available to you.

You can now see your stone item appearing on the slate!

<img src="https://github.com/user-attachments/assets/027b977f-eae3-4f4d-830e-75ad4c40748a" width=720>

You will notice that upon hovering your new tile, it has no tooltip at all. This is because we need to define one. Tooltips are one of many properties we can set on a tile.

Here's a tile called "Click Me!" which sends the player a message when it is clicked.

```kt
tile(Items.STONE) {
    tooltip("Click Me!")

    onGenericClick { slate, tile, context ->
        val player = context.player
        player.sendMessage(Text.literal("Oh, you clicked me!"))
    }
}
```

<img src="https://github.com/user-attachments/assets/5a497620-637f-4b32-a64b-e3d6222541d7" width=720>

# The End

You've made your first slate! I hope that was as simple as it comes. With only 12 lines of code, you can define a custom screen with a tile and a title.

Here's the full code we created:

```kt
val slate = slate {
    title = Text.literal("Hello, world!")

    tiles {
        this[4, 2] = tile(Items.STONE) {
            tooltip("Click Me!")

            onGenericClick { slate, tile, context ->
                val player = context.player
                player.sendMessage(Text.literal("Oh, you clicked me!"))
            }
        }
    }
}

slate.open(player)
```

> [!TIP]  
> Tiles and titles are both updated dynamically for clients. This means you can modify those values and changes will be reflected for players without any extra method calls.
