On the title screen, the markings on Rayquaza fade between two different colors, like so:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/title_screen_easy_fade_colors/title_screen_fade_original.gif)

Well, what if we wanted to change it so the markings faded to a color other than yellow? The vanilla code makes this difficult, as it basically hard codes it to fade to that exact yellow color. I have altered the code to allow you to fade from and to whatever colors you want. It can even work on multiple different palette colors individually!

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