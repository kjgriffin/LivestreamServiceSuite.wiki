## How Lutheran Service Builder shows Hymns

In Lutheran Service Builder, hymns are a collection of images. Each line of music is an image, and then each line of text (1 per verse) is an image.

Example, in a 'typical' 4 verse hymn, with 4 lines of music, Lutheran Service Builder uses 20 images to show it:

    MUSIC, Line 1
    Verse 1, Line 1
    Verse 2, Line 1
    Verse 3, Line 1
    Verse 4, Line 1
    MUSIC, Line 2
    Verse 1, Line 2,
    Verse 2, Line 2,
    Verse 3, Line 2,
    Verse 3, Line 2, ... etc

However, certain liturgy elements (where there aren't verses) have the text backed into the same image as the music line (i.e. Old Testament Canticle).

    MUSIC + text, Line 1,
    MUSIC + text, Line 2, ... etc

## How `#stitchedimage` works

The default layout algorithm that `#stitchedimage` implements ingests all referenced image asses in the order provided. It then looks at the height of each image asset, to classify the image as either: Music, Text, or Refrain. Music is distinctively taller than text. Refrain is slightly taller than Music.
It then begins to make associations on the following assumption, all 'text' type images are 'attached' to the previous Music/Refrain image. A limitation of the algorithm is it only supports ending refrains, that is refrains at the end of the hymn. This is because all music (in the case of multiple lines of refrain music) after the first detected 'refrain' image is assumed to be a continuation of the refrain.

The algorithm will then attempt to place the entire hymn on the same slide, but if it determines the total height is to large to fit, it will next try to go verse by verse. This algorithm will place all music lines (as well as the full refrain) on each slide, and then for each music line, select the attached text line that corresponds to the current iteration's verse.

## Manual Stitching Option

In a few cases, the general algorithm either fails, or produces sub-optimal results. This is where stitching the hymn by hand can be useful.
To do this:

1. supply an extra parameter to `#stitchedimage` -> `#stitchedimage("Hymn", "Title", "...", "...")(manualstitch)`

2. in the body of the command, prior to the asset list, specify two new pieces of information:
- how the images should be parsed
- how to stitch the images

e.g.

    #stitchedimage("Hymn", "Title", "", "copyright")(manualstitch)
    {
        parsedef[(16,1:3,v)];
        stitching[v(1);v(2);v(3);];
        Asset_0_0;
        Asset_0_0;
        Asset_0_0;
        ... additional assets ...
    }

## `parsedef`

This informs the sewing engine how to interpret the provided image assets. The definition is enclosed by `[]` and must end with a `;`

`parsedef` accepts an unbounded set of 'blocks' which are enclosed by `()` and separated by `,`
each block contains 3 pieces of information (separated by `,` with no whitespace).

1. The total number of assets that belong in the block. (Assets are captured sequentially, from first listed to last listed)
2. The ratio of 'music' to 'text' assets. (Must be 1:<number>)  *NOTE* if text is part of music, still use a 1:1 ratio
3. A user defined 'tag' to reference the block by

e.g. Using the same example of a 4 verse hymn of 4 music lines, you could replicate the automatic parsing behaviour by manually defining the following `parsedef`

`parsedef[(20,1:4,hymn)]`

In this example, the first 20 assets are captured by the block, tagged as 'hymn'. The assets are captured using a 1:4 ratio. This means the first image is assumed to be music, and the next 4 images are assumed to be text. The algorithm continues to associate the remaining captured assets using the same pattern. It is therefore imperative that the user ensures the total captured assets can evenly be divided by the capture ratio.

## `stitching`

This informs the sewing engine how to place the various images and when to generate slides.

`stitching` accepts an unbounded set of tag calls, which are separated either by `,` or by `;`. Tags separated by `,` will be accumulated, and placed onto the same slide. Using the `;` will force a slide break, and all subsequent tags will be placed on the next slide.

Tags can be called arbitrarily, in any order, multiple times if so desired. Tags must exist (i.e. have been defined in the `parsedef`).
For tags that have captured assets at ratios higher than 1:1, they may be called with a parameter, to indicate the index of 'text' lines to supply for this call. By default, if not specified, the first (if any) text line will be supplied.

e.g. Continuing with the above example, to render the hymn, onto 2 slides, with 2 verses each slide, you could provide the following `stitching` pattern

`stitching[hymn(1.2);hymn(3.4)];`

*Note* the use of the `;` separator used to force the 3rd and 4th verse onto a new slide. The call to the hymn tag has also been supplied with multiple arguments, separated by `.`. Because the tag is the same, the music line won't be repeated, and instead 2 lines of text will be inserted for each line of music.

## Complex Example

<img width="299" height="281" alt="474Example" src="https://github.com/user-attachments/assets/05e032b7-3f62-403a-ad9c-1aaa8bf8323c" />

Take the hymn #474 from LSB

This hymn has 5 verses of 3 lines of music, with a post refrain of 2 lines.

The following will render the hymn across 3 slides, with verses 1 & 2 + refrain on the first slide, verses 3 & 4 + refrain on the second slide and verse 5 + refrain on the third slide.

    parsedef[(18,1:3,verse),(4,1:2,refrain)];
    stitching[verse(1.2),refrain;verse(3.4),refrain;verse(5),refrain;];
