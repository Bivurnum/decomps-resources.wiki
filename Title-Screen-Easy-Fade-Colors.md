On the title screen, the markings on Rayquaza fade between two different colors, like so:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_original.gif)

Well, what if we wanted to change it so the markings faded to a color other than yellow? The vanilla code makes this difficult, as it basically hard codes it to fade to that exact yellow color. I have altered the code to allow you to fade from and to whatever colors you want. It can even work on multiple different palette colors individually!

*Thanks to mudskipper13 for the RGB2GBA macro suggestion and katieix for the inspiration!*

## The Code
Find the `UpdateLegendaryMarkingColor` function at the bottom of the src/title_screen.c file. Replace the entire function with this:

```C
struct FadeColors
{
    u16 color1;
    u16 color2;
    u8 colorIndex;
};

#ifndef RHH_EXPANSION
#define RGB2GBA(r, g, b) (((r >> 3) & 31) | (((g >> 3) & 31) << 5) | (((b >> 3) & 31) << 10))
#endif

static const struct FadeColors sFadeColors[] = {
/*
    {
        .color1 = RGB2GBA(, , ),
        .color2 = RGB2GBA(, , ),
        .colorIndex = 
    }
*/
    {
        .color1 = RGB2GBA(0, 74, 98),
        .color2 = RGB2GBA(255, 255, 96),
        .colorIndex = 15
    }
};

static void UpdateLegendaryMarkingColor(u8 frameNum)
{
    if ((frameNum % 4) == 0) // Change color every 4th frame
    {
        s32 intensity = (((Cos(frameNum, 128) + 128) * 10) / 250);
        s32 r;
        s32 g;
        s32 b;
        u16 color;
        u32 i;

        for (i = 0; i < ARRAY_COUNT(sFadeColors); i++)
        {
            if (intensity == 0)
            {
                color = sFadeColors[i].color2;
            }
            else
            {
                if (GET_R(sFadeColors[i].color1) <= GET_R(sFadeColors[i].color2))
                    r = (GET_R(sFadeColors[i].color2) - (((GET_R(sFadeColors[i].color2) - GET_R(sFadeColors[i].color1)) * intensity) / 10));
                else
                    r = (GET_R(sFadeColors[i].color2) + (((GET_R(sFadeColors[i].color1) - GET_R(sFadeColors[i].color2)) * intensity) / 10));

                if (GET_G(sFadeColors[i].color1) <= GET_G(sFadeColors[i].color2))
                    g = (GET_G(sFadeColors[i].color2) - (((GET_G(sFadeColors[i].color2) - GET_G(sFadeColors[i].color1)) * intensity) / 10));
                else
                    g = (GET_G(sFadeColors[i].color2) + (((GET_G(sFadeColors[i].color1) - GET_G(sFadeColors[i].color2)) * intensity) / 10));

                if (GET_B(sFadeColors[i].color1) <= GET_B(sFadeColors[i].color2))
                    b = (GET_B(sFadeColors[i].color2) - (((GET_B(sFadeColors[i].color2) - GET_B(sFadeColors[i].color1)) * intensity) / 10));
                else
                    b = (GET_B(sFadeColors[i].color2) + (((GET_B(sFadeColors[i].color1) - GET_B(sFadeColors[i].color2)) * intensity) / 10));

                color = RGB(r, g, b);
            }
            
            LoadPalette(&color, BG_PLTT_ID(14) + sFadeColors[i].colorIndex, sizeof(color));
        }
    }
}
```

## Changing the Colors
The only thing you have to edit to change the fade colors are the entries in the `sFadeColors` array. The commented out section is a template for you to easily add more entries to the table. Multiple entries should be separated by commas.

The `.color1` value is the color you want the fade to start from.  
The `.color2` value is the color you want the start color to fade into.  
The `.colorIndex` value is the index within palette 14 of the color you want to be faded.

For example, the existing entry has the vanilla colors. The starting color is the dark green of Rayquaza's body (0, 74, 98) and the fade color is the yellow (255, 255, 96). The color index within the palette is 15 (the very last color).

If we wanted to change the fade color to magenta, we would change the entry to look like this:
```C
    {
        .color1 = RGB2GBA(0, 74, 98),
        .color2 = RGB2GBA(255, 0, 255),
        .colorIndex = 15
    }
```

Now the title screen will look like this:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_magenta.gif)

Now, what if we wanted another color to fade alongside the magenta? We can just add an additional entry to the `sFadeColors` array.

For example, if I wanted Rayquaza's body to start dark blue and fade into the original dark green, I might add an additional entry that looks like this:
```C
    {
        .color1 = RGB2GBA(0, 24, 96),
        .color2 = RGB2GBA(0, 74, 98),
        .colorIndex = 11
    }
```

Now both colors are fading simultaneously:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_magenta_and_blue.gif)

## Push it to the Limit
You can add as many entries to the array as you need. Here's an example with 15 different colors fading simultaneously:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_15_colors.gif)

Go crazy!