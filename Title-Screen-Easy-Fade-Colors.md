On the title screen, the markings on Rayquaza fade between two different colors, like so:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_original.gif)

Well, what if we wanted to change it so the markings faded to a color other than yellow? The vanilla code makes this difficult, as it basically hard codes it to fade to that exact yellow color. I have altered the code to allow you to fade from and to whatever colors you want. It can even work on multiple different palette colors individually!

*Thanks to katieix for the inspiration!*

## The Code
Find the `UpdateLegendaryMarkingColor` function at the bottom of the src/title_screen.c file. Replace the entire function with this:

```C
struct FadeColors
{
    s32 r;
    s32 g;
    s32 b;
    s32 r2;
    s32 g2;
    s32 b2;
    u8 colorIndex;
};

static const struct FadeColors sFadeColors[] = {
/*
    {
        .r = ,
        .g = ,
        .b = ,
        .r2 = ,
        .g2 = ,
        .b2 = ,
        .colorIndex = 
    }
*/
    {
        .r = 0,
        .g = 9,
        .b = 12,
        .r2 = 31,
        .g2 = 31,
        .b2 = 12,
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
            if (sFadeColors[i].r <= sFadeColors[i].r2)
                r = (sFadeColors[i].r2 - (((sFadeColors[i].r2 - sFadeColors[i].r) * intensity) / 10));
            else
                r = (sFadeColors[i].r2 + (((sFadeColors[i].r - sFadeColors[i].r2) * intensity) / 10));

            if (sFadeColors[i].g <= sFadeColors[i].g2)
                g = (sFadeColors[i].g2 - (((sFadeColors[i].g2 - sFadeColors[i].g) * intensity) / 10));
            else
                g = (sFadeColors[i].g2 + (((sFadeColors[i].g - sFadeColors[i].g2) * intensity) / 10));

            if (sFadeColors[i].b <= sFadeColors[i].b2)
                b = (sFadeColors[i].b2 - (((sFadeColors[i].b2 - sFadeColors[i].b) * intensity) / 10));
            else
                b = (sFadeColors[i].b2 + (((sFadeColors[i].b - sFadeColors[i].b2) * intensity) / 10));

            if (intensity == 0)
            {
                r = sFadeColors[i].r2;
                g = sFadeColors[i].g2;
                b = sFadeColors[i].b2;
            }

            color = RGB(r, g, b);
            LoadPalette(&color, BG_PLTT_ID(14) + sFadeColors[i].colorIndex, sizeof(color));
        }
   }
}
```

## Changing the Colors
The only thing you have to edit to change the fade colors are the entries in the `sFadeColors` array. The commented out section is a template for you to easily add more entries to the table. Multiple entries should be separated by commas.

The `.r`, `.g`, and `.b` values make up the color you want the fade to start from.  
The `.r2`, `.g2`, and `.b2` values make up the color you want the start color to fade into.  
The `.colorIndex` value is the index within palette 14 of the color you want to be faded.

For example, the existing entry has the vanilla colors. The starting color is the dark green of Rayquaza's body (0, 9, 12) and the fade color is the yellow (31, 31, 12). The color index within the palette is 15 (the very last color).

If we wanted to change the fade color to magenta, we would change the entry to look like this:
```C
    {
        .r = 0,
        .g = 9,
        .b = 12,
        .r2 = 31,
        .g2 = 0,
        .b2 = 31,
        .colorIndex = 15
    }
```

Now the title screen will look like this:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_magenta.gif)

Now, what if we wanted another color to fade alongside the magenta? We can just add an additional entry to the `sFadeColors` array.

For example, if I wanted Rayquaza's body to start dark blue and fade into the original dark green, I might add an additional entry that looks like this:
```C
    {
        .r = 4,
        .g = 16,
        .b = 31,
        .r2 = 0,
        .g2 = 9,
        .b2 = 12,
        .colorIndex = 11
    }
```

Now both colors are fading simultaneously:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_magenta_and_blue.gif)

## Color Formats
It is worth noting that the GBA uses RGB color values between 0 and 31. This is different than the RGB color values that image editors use, which range from 0 to 255.

To convert between them, just divide the color values by 8 and round to the nearest whole number. For example, Rayquaza's dark green body color values in the png are 0, 74, 98. To convert, you would do this:

0 is just 0.  
74 / 8 = 9.25 -> Rounds to 9.  
98 / 8 = 11.75 -> Rounds to 12.  
Thus, 0, 9, 12 in the array.

## Push it to the Limit
You can add as many entries to the array as you need. Here's an example with 15 different colors fading simultaneously:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_15_colors.gif)

Go crazy!