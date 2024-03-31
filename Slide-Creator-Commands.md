# Slide Creation Steps

**N.B.** If using a Slide Creater version lower than 1.7.2.020, ensure Display Settings > Scaling is set to 100% on all monitors connected to your system.  If any monitor has a different value, the liturgy slides will render the wrong size and the text will be incorrectly spaced.

## Worship Service Slides

**N.B.** For communion Sundays: even though the distribution is typically not streamed, make the slide deck for the full service, this is so the portions after communion can be shown on the displays in the church parlour.

1. Log in to Lutheran Service Builder.  Make a copy of the service to avoid altering the original.  Add your initials to the beginning of the copy.

2. Click on the copy.  Click the link for _Prepare Bulletin_.

3. On the bulletin, use Save As.  Put the saved webpage (.html file) + associated file folder in Service Prep OneDrive folder.

4. Open Slide Creater.  
    * Depending on the church season, you may need to import a new color scheme.  These will have names of the format `Xenon.<colour>.lib.json` and will 
      be in the Livestream Prep folder.  Download the file.  In Slide Creater, switch to the Layouts tab and use the Import Library button to import the 
      file.`
    * If using PIP Hymns and Creeds check the boxes `UsePIPHymns` and `UsePIPCreeds`.  
      **N.B.** When opening a presentation with PIP Hymns in Integrated Presenter, you'll need conditions enabled.  Refer to the Stream Operators Checklist for this.
      ![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ImportWithPips.png)
    * Also, as of Slide Creater 1.8.0.11, check the box for ForcePsalmsAsTitledLiturgy
    * In Slide Creater, on the Assets tab, import the HTML bulletin file saved from Lutheran Service Builder.

5. Click Render, check for warnings, errors, required manual interventions.

6. Add the required assets: title slide, bells audio file, pre-recorded anthem video file if applicable.
**N.B.** Remove non alphanumeric characters (parentheses, etc.) from asset file names before importing, otherwise Slide Creater will give compile errors.

7. Make the required manual interventions: prelude, anthem, sermon, postlude.  Refer to the command reference below in this page.
Change any part of the lines containing `MANUAL UPDATE` - the color will change from grey and it will be ignored in future rendering.

8. For the new anthem format that uses Dynamic Control, set the key-value pairs as follows for the anthem graphic overlay:
```
            #html
            {
                text[title]{Anthem-Title-Goes-Here}
                text[author]{Composer-Name-Goes-Here}
                text[band]{Accompanist-Name-Goes-Here}
                text[name]{Performer-Name-Goes-Here}
            }
```
9. There may be differences between the 8:30 service which is typically not streamed, and the 11:00 service which is streamed.  
If streaming only the 11:00 service, you may remove anything that appears only for 8:30.  For example, it's common to have an Alleluia and Verse at 8:30, and an anthem at 11:00, so you could remove the Alleluia and Verse.

10. **Distribution Hymns** - we avoid showing the distribution on the stream, therefore, switch the PIP fill source from the Back Camera to the organ camera.  This is done automatically in newer versions of Slide Creator. Inside the `#script` block for each distribution hymn, verify the PIP source is set to:

    ```@<1>arg1:USK1Fill(5)[Fill PIP ORGAN];```

* On days when the distribution hymns are played on the grand piano, we'll use the new grand piano camera to avoid getting worshippers in-frame as they return to their seats.  Refer to the Stream Operator Checklist on how to route the grand piano camera.

10. Render again, ensure there are no errors or manual interventions required.

11. Publish the slides, and upload them to the livestream slides OneDrive folder.

**Important**: Always publish slides to an empty folder.  If you need to rework any slides and re-publish, delete the folder contents before re-publishing.

## Bible Study Slides

**N.B.** If using a Slide Creater version of `1.10.1` or higher, you must use a newer template that is compatible with the Dynamic Controls feature of Integrated Presenter.  Slide Creater versions `1.10.1` and up will no longer render Bible Study presentations made based on the old `BibleClassTemplate.trusty.zip` template.  You also must have the Google Chrome browser installed on your system.

1. Download the `WIP_BIBLE_CLASS_TEMPLATE_20230603.trusty.trusty.zip` template from the livestream-serviceprep > templates folder.  Also download the thumbnail image for the week.

2. In Slide Creater > File > Trusty Open -- open the template.

3. Add Assets button - add the thumbnail image file.

4. Update the value for `img[thumbnail](image-file-name)` to match the name of the thumbnail asset.

5. Update the other required `Manual Update` locations: `title`, `presenter`, `year`, `month`, `day`.  Also update the `EndPage Thumbnail` asset value to match the name of the thumbnail asset.

6. Render the slides, and if there are no issues, Publish.  Upload the slides to the livestream slides OneDrive folder.

## Troubleshooting

### Issue: Failed to generate project.  Something went wrong after the project was compiled.

Stack trace shows `Xenon.LayoutEngine.L2.ComplexTextLayoutEngine.GenerateSlides()` makes a Linq call to calculate an average, and that errors due to the sequence having no elements.

### Solution

Slide creator did not parse a multi-part scripture reading properly.  Check the readings for something like this:

```
    ctext={
      <block>
      </block>
    }
```

Delete everything between the curly braces.  Leave the cursor between the braces.  Then, open the Tools menu > Generate Arbitrary Reading (Complex).

Break the reading into parts. For example, if the original reading that caused the problem was `Hebrews 4:14–16; 5:7–9`

Enter: `Hebrews 4:14–16`
When prompted for a translation, enter `NIV`.

This will insert the complex reading block for the first part.  Repeat for the second part `Hebrews 5:7–9`.

### Issue: Error Rendering Slide - OpenQA.Selenium.WebDriverException: Disconnected: Not connected to DevTools

### Solution

This has been observed after a failed compilation such as one caused by the scripture parsing issue described above.  Restarting slide creator has worked to make the error go away.

# Slide Creator Command Reference

[Download as PDF](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/Commands.pdf)

Below are the following recognized commands:


- [set](#set)

- [liturgy](#liturgy) - deprecated
- [break](#break)
- [liturgyresponsive](#liturgy-responsive)

- [tlverse](#titled-liturgy-verse) - deprecated

- [video](#video)
- [fullimage](#full-image)
- [fitimage](#fit-image)
- [autofitimage](#auto-fit-image)
- [litimage](#liturgy-image)
- [stitchedimage](#stitched-image)

- [reading](#reading)
- [sermon](#sermon)
- [anthemtitle](#anthem-title)
- [2title](#two-line-title)

- [texthymn](#text-hymn)
- [verse](#verse)


- [apostlescreed](#apostles-creed)
- [nicenecreed](#nicene-creed)
- [lordsprayer](#lords-prayer)
- [copyright](#copyright)
- [viewservices](#view-services)
- [viewseries](#view-series)

- [Resource](#resource)
- [Common Scripts](#common-scripts)
- [Script](#script)

- [Automation Commands](#automation-commands)

# Set

Sets a project-wide variable.

## Use:

    #set("<somevariable>", "<somevalue>")

## Params:

### somevariable \<string>
- name of the project variable

### somevalue \<string>
- value to set the variable to

Current variables used by project:

## Variable: 'otherspeakers'
Use: 'speakeridentifier-speakertext'

    #set("otherspeakers", "Pastor:-P")

## Variable: 'litspeakertextcol'
Use: 'red,green,blue'

    #set("litspeakertextcol", "255, 0, 0")

## Variable: 'littextcol"
Use: 'red,green,blue'

    #set("littextcol", "255, 0, 0")

## Variable: 'litbackgroundcol'
Use: 'red,green,blue'

    #set("litbackgroundcol", "255, 0, 0")

## Variable: 'global.rendermode.alpha'
Use: 'premultiplied'

    #set("global.rendermode.alpha", "premultiplied")


# Liturgy Responsive

Used to define a block of liturgy with statements and responses.

## Use:

    #liturgyresponsive {
        <line speaker='aCaller'>
         <text>A statement.</text>
        </line>
        <line speaker='aResponder'>
         <text>A response.</text>
        </line>
    }

## Speakers

Callers are:

- P - Pastor
- A - Assistant
- L - Leader

Responders are:

- R - Responder
- C - Congregation

The sign of the cross can be inserted by using the symbol ' T ' with the LSBSymbol altfont.

## Render Behaviour

    #liturgyresponsive
    {
     <line speaker='P'>
      <text>In the name of the Father and of the </text>
      <text altfont='LSBSymbol'>T</text>
      <text> Son and of the Holy Spirit.</text>
     </line>
     <line speaker='C'>
      <text>Amen.</text>
     </line>
    }

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleLiturgyResponsive.png)

# Liturgy - deprecated

Used to apply liturgy layout rules to text.

## Use:

    #liturgy[(<speakerstartonline>)] {

    }

## Params:

### speakerstartonline \<bool> (default=false)
- True: Only detects speakers at the start of a line


Will search source text for *speakers* and then assign lines to them.

## Speakers
The default speakers are:

- P - Pastor
- C - Congregation
- A - Assistant
- L - Leader
- R - Responder
- $ - None

Setting the project variable '[otherspeakers](#variable:-'otherspeakers')' will add user defined speakers d

Accepts an optional parameter to determine if it should only recognize speakers if they start a line (default = false)

    // Default use
    #liturgy {
    P Some example text.
    C This is cool.
    }
    
    // With Parameter
    #liturgy(true) {
    P this should P only detect one speaker.
    }


In the Liturgy source text the character sequence ' T ' will be rendered as a special LSBSymbol character 'T'

## Render Behaviour
All the text within the {} of the #liturgy command will be split onto slides that look like:

    #liturgy {
    P This is some example text.
    C To give you and idea of what to expect.
    }

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleLiturgy1.png)


# Break

## Use:
    liturgy...
    #break
    liturgy...

The break command is valid within the #liturgy source text. It will force a slide break.

    #liturgy {
    P Some content that fits on one slide.
    #break
    C This will be forced onto a second slide.
    }


# Titled Liturgy Verse - deprecated

Renders Liturgy As Centred Text with a title and refence.

## Use:

    #tlverse("<title>", "<reference>", "<drawspeaker>") {
        ...content...
    }

## Params:

### title \<string>
- Slide Title
### reference \<string>
- Slide Reference
### drawspeaker \<string>
- Draw Speaker Labels "true", "false"

## Render Behaviour

Speakers are detected, but not rendered. The renderer will attempt to fit all the text onto the slide, cramming it in if needed.

Example:

    #tlverse("Title", "reference", "false") {
    $ Line 1 of text here.
    $ Second longer line of text here that will be wrapped eventually as it is long enough that it needs 2 lines.
    }

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleTLVerse1.png)

Example:

    #tlverse("Title", "reference", "true") {
    P Line 1 here.
    C Line 2 here.
    }

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleTLVerse2.png)

# Video

## Use: 
    #video(<assetname>)

## Params:

### assetname \<string>
- Refers to an asset name from the project assets.

This command is automatically used when a video asset is inserted as 'Insert'

## Render Behaviour

The video will be inserted as a slide.


# Full Image

## Use:

    #fullimage(<assetname>)

## Params:

### assetname \<string>
- Refers to an asset name from the project assets.

## Render Behaviour

Renders the image unscaled.

# Fit Image

## Use:

    #fitimage(<assetname>)

### assetname \<string>
- Refers to an asset name from the project assets.

This command is automatically used when a image asset is inserted as 'Insert'

## Render Behaviour

Renders the image with uniform scaling up/down so that the limiting dimension is not clipped.

# Auto Fit Image

## Use:
    '#autofitimage('<assetname>')' ['('<invert-color>')'] ['['['('<color-convert>')'][<key-type>]']']

### assetname \<string>
- Refers to an asset name from the project assets.
### invert-color \<bool> (Optional)
- Will invert color of every pixel only if "true"
- Would also be applied if global project variable 'invert-autofit' is set
### color-convert
    'cc-bw-'(<threshold>)
    
    e.g. 'cc-bw-145'
- Will force image dichotomization to black and white where every pixel with an R, G, or B value whose difference from its respective RGB value for Black is greater than the threshold will be forced White, while all those pixels within tolerance will be forced true Black
### key-type \<string> (To Be Deprecated)
- Used to change slide type from 'Full' to the provided value
- Only current value accepted is 'chroma' which changes the slide's render type from 'Full' to 'ChromaKeyStill'
- Not known to work with the latest versions of Integrated Presenter
    - Last supported build: Livestream Service Suite 1.5 [v1.5(1ac4ae9)]

This command is automatically used when an asset is inserted as 'Hymn'

#### Summary
Renders the image with uniform scaling up/down so that the limiting dimension is not clipped. Auto detects the 'true' size of the image by inspecting every pixel in the image to find the outer pixel for each direction (top, bottom, left, right) that is not white.
Fills only 93% of slide to pad the image with a white border

### Technical Implementation

Meant for rendering Hymns. The rendering process will be applied in the following sequence:

1. Crop to bounds
    - Will crop image to Top, Bottom, Left, Right based on 'first' non-white pixel found.
2. Resize
    - Applies a uniform scale (limited by earliest bound (width/height))
    - Rescale to fill 93%
    - 7% White border left
3. (Optional) Color correction (dichotomization)
    - Set pixels to equal match if within tolerance, else force to extreme
4. (Optional) Color Inversion
    - Per-pixel inversion. New color calculated by 255-R, 255-G, 255-B
    - Removes all transparency. Alpha is set to 255.

## Render Behaviour

    #autofitimage(<asset-name>)

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleAutoFit.png)

    #autofitimage(<asset-name>)(true)

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleAutoFitInvertColor.png)

    #autofitimage(<asset-name>)[(cc-bw-148)]

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleAutoFitCC.png)

    #autofitimage(<asset-name>)(true)[(cc-bw-148)]

- Note that color correction currently has no effect if image inversion is applied

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleAutoFitInvertCC.png)

# Liturgy Image

## Use:
    #litimage(<assetname>)

### assetname \<string>
- Refers to an asset name from the project assets.

This command is automatically used when an asset is inserted as 'Liturgy'

## Render Behaviour

Renders the image with uniform scaling up/down so that the limiting dimension is not clipped, based on the 'true size' and then fills 93% available area. Will invert image colors so that black is rendered white and white is rendered black.

    #litimage(<asset-name>)

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleLiturgyImage.png)


# Stitched Image

## Use:
    #stitchedimage(<type>, <title>, <reference>, <copyrightinfo>){
    asset1;
    asset2;
    asset3;
    etc...
    }

## Params:

### type \<string>
- Type of item, e.g. Hymn

### title \<string>
- Title of the item, e.g. From All That Dwell Below the Skies

### reference \<string>
- Source of the hymn, e.g. LSB 816

### copyrightinfo \<string>
- Copyright information, e.g. Tune and text: Public domain

## Render Behaviour

The list of assets (e.g. hymn music and lyric images) will be rendered into as many slides as necessary to display
the hymn verses and chorus/refrain with music inline.  The hymn title, source, and copyright information will be displayed on the first slide.

Example:
    
    #stitchedimage("Hymn", "From All That Dwell Below the Skies", "LSB 816", "Tune and text: Public domain") {
    Hymn_816 From All That Dwell Below the Skies_0_0;
    Hymn_816 From All That Dwell Below the Skies_1_1;
    Hymn_816 From All That Dwell Below the Skies_2_2;
    Hymn_816 From All That Dwell Below the Skies_3_3;
    }   

**TODO**: Add example slides

# Reading

## Use:

    #reading("<name>", "<reference>")

## Params:

### name \<string>
- name to call the reading. (e.g. First Reading, Gospel)

### reference \<string>
- verse reading is from

## Render Behaviour

    #reading("First Reading", "Somewhere 3:5-18")

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleReading1.png)


# Sermon

## Use:

    #sermon("<name>", "<reference>", "<preacher>")

## Params:

### name \<string>
- sermon title
### reference \<string>
- text sermon is based upon
### preacher \<string>
- name of the preacher

## Render Behaviour

*The sermon slide will also instruct Integrated Presenter to restart the general purpose timer 1.

    #sermon("'An Insightful Sermon'", "Based Upon Somewhere 2:4-14", "The Rev. Preacher")

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleSermon1.png)

# Anthem Title

## Use:

    #anthemtitle("<name>", "<musician>", "<accompanist>", "<credit>")

## Params:

### name \<string>
- name of the anthem
### musician \<string>
- the main performer(s)
### accompanist \<string>
- the accompanists
### credit
- credits/author of piece

## Render Behaviour

    #anthemtitle("Anthem Name", "Main Musician", "Accompanied by (instrument)", "by a Composer")

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleAnthemTitle1.png)

# Two Line Title

## Use:

    #2title("<majortext>", "<minortext>", "<orientation>")

## Params:

### majortext \<string>
- the main line of text
### minortext \<string>
- the secondary line of text
### orientation \<string> (default = 'horizontal')
- the layout direction of the lines
- Horizontal layout = both on middle line. Main line left justified (bold). Minor line right justified.
- Vertical layout = two lines. Main line top (centre justified, bold). Minor line bottom (centre justified)

## Render Behaviour

    #2title("THE MAIN LINE", "Secondary Text line", "vertical")

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/Example2TitleVertical.png)

    #2title("THE MAIN LINE", "Secondary Text line", "horizontal")

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/Example2TitleHorizontal.png)

# Text Hymn

## Use:

    #texthymn("<title>", "<hymnname>", "<tune>", "<number>", "<copyright>")
    {
        ...#verse{}...
    }

## Params:
### title \<string>
- Slide title
### hymnname \<string>
- Name of the Hymn
### tune \<string>
- Name of Tune (if different)
### number \<string>
- Hymn number and verses
### copyright \<string>
- Copyright info for hymn

Note: Requires at least one [verse](#verse) to render the hymn.
Each verse is rendered on a sperate slide.

# Render Behaviour

    #texthymn("Hymn Title", "Hymn Name", "Alt Tune Name", "Hymnal #111", "Copyright stuff that needs to be put there, but that no-one actually reads")
    {
    #verse {
    Line 1
    Line 2
    Line 3
    Line 4
    } 
    }

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleTextHymn1.png)


# Verse

Only valid in a [#texthymn](#text-hymn) command.
Defines the lyrics for a verse.

## Use:

    #verse(<verse-name>) {
        ...lines...
    }

### verse-name /<string> (Optional)
- adds a verse title displayed under the hymn title

## Render Behaviour
Each line will be rendered as one line. No attempt will be made to fit lines that are too large/small. Lines will be spaced equidistant vertically.

    #texthymn("Hymn Title", "Hymn Name", "Alt Tune Name", "Hymnal #111", "Copyright stuff that needs to be put there, but that no-one actually reads") {
    #verse(Verse Title){
    #Line 1
    #Line 2
    #Line 3
    #Line 4
    }
    }

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleTextVerse.png)

# Lords Prayer

Prefab slide.

## Use:

    #lordsprayer

## Render Behaviour
Inserts the prebuilt slide for the Lord's Prayer.

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleLordsPrayer.png)

# Apostles Creed
Prefab slide.
## Use:
    #apostlescreed
## Render Behaviour
Inserts the 3 prebuilt slides for the Apostles' Creed.

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleApostlesCreed1.png)
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleApostlesCreed2.png)
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleApostlesCreed3.png)

# Nicene Creed
## Use:
    #nicenecreed
Prefab slide.
## Render Behaviour
Inserts the 5 prebuilt slides for the Nicene Creed.
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleNiceneCreed1.png)
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleNiceneCreed2.png)
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleNiceneCreed3.png)
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleNiceneCreed4.png)
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleNiceneCreed5.png)

# Copyright
## Use:
    #copyright
Prefab slide.
## Render Behaviour
Inserts the prebuilt slide for the copyright notice.
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleCopyright.png)

# View Services
## Use:
    #viewservices
Prefab slide.
## Render Behaviour
Inserts the prebuilt slide for the service information.
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleViewServices.png)

# View Series
## Use:
    #viewseries
Prefab slide.
## Render Behaviour
Inserts the prebuilt slide for the series information.
![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/SlideCreator/img/ExampleViewSeries.png)

# Resource

## Use:
    #resource("<assetname>", "<type>")
## Params:
### assetname \<string>
- Asset Name. Name of asset when after importing as asset.
### type \<string>
- Asset Type. "audio", "video", "image". Specifies the export type when including in the slides folder.

Rendered as a file copy. File renamed to Resource_\<assetname>

## Example:

    #resource("Bells1", "audio")

### Rendered as:

Resource_Bells1.wav

# Common Scripts

## liturgyoff

    #liturgyoff(<title>)

### title \<string>
- title to name script

e.g.

    #liturgyoff

equivalent to (where default = 'Liturgy Off'):

    #script {
        #<title-or-default>;
        @arg0:DSK1FadeOff[Kill Liturgy];
        @arg1:DelayMs(1000);
    }

## organintro

    #organintro

equivalent to:

    #script {
        #Organ Intro;
        @arg1:PresetSelect(5)[Preset Organ];
        @arg1:DelayMs(100);
        @arg0:AutoTrans[Take Organ];
    }

*** NOTE: This is not recommended for automating transitions directly between 'Full' slide sources and the organ. (would want to add: @arg1:DelayMs(1000); to clear the auto transition before having the slide advance).

# Script

## Use:

    #script {
        // contents here
    }

## Rendered as:

Each script will be rendered as an Action Slide and keyed fully transparent.

# Automation Commands

The scripting language accepts the following commands:

## Arg 0 Commands
- AutoTrans
- CutTrans
- AutoTakePresetIfOnSlide
- DSK1On
- DSK1Off
- DSK1FadeOn
- DSK1FadeOff
- DSK2On
- DSK2Off
- DSK2FadeOn
- DSK2FadeOff
- USK1On
- USK1Off
- USK1SetTypeChroma
- USK1SetTypeDVE
- RecordStart
- RecordStop
- OpenAudioPlayer
- PlayAuxAudio
- StopAuxAudio
- PauseAuxAudio
- ReplayAuxAudio
- PlayMedia
- PauseMedia
- StopMedia
- RestartMedia
- MuteMedia
- UnMuteMedia
- DriveNextSlide
- Timer1Restart

## Arg 1 Commands
- PresetSelect(\<int>) // uses the physical sourceID
- ProgramSelect(\<int>) // uses the physical sourceID
- AuxSelect(\<int>) // uses the physical sourceID
- DelayMs(\<int>) // milliseconds
- LoadAudioFile(\<string>) // exported resource filename

## Syntax

Within the script command body, the following commands syntax is used.

    ('#'<TITLE>) | ((!fullauto) | (['@']'arg0:'<COMMAND_A0>) | (['@']'arg1:'<COMMAND_A1>'('<PARAM>')'))['['<MESSAGE>']'] ';'

Commands are single-line. Commands end with ';'

## Title Command

    #<title>;

Prefixed with '#' text after is marked as the title. (Only visible on the preview of the slide in Integrated Presenter)

## Drive Type Command

    !fullauto;

This marks the slide as fully automated. When the last major action is completed, the automation system will advance to the next slide.

** NOTE **

NO automation will be run on the second slide. i.e. if you're not setup for liturgy and you have a fullauto action slide followed by a liturgy slide, when the fullauto slide's actions are completed it will advance the slide state to the liturgy slide. HOWEVER, the typical automation for liturgy type slides (take preset source if current is slide source then fade on DSK1) WILL NOT occur.

It is expected that since there is an action slide, the action slide will be expected to include the necessary actions for the next slide that would otherwise be handled automatically.

## Statements

There are two types of statements.
1. arg0 statements
2. arg1 statements

arg0 statements take no parameters
arg1 statements take one parameter

Commands can either be executed in setup, or main action mode. Setup actions are run before the presentation transitions to the next (action) slide. Main action slides are executed immediately after the presentation has switched to the action slide.

Setup actions are notated with '@'




## Arg 0 Command

Arg 0 commands take no parameters. They are executed sequentially in the order written.

### Basic Usage
    arg0:<command_name>;
    @arg0:<command_name>;

E.g.

    arg0:DSK1On;

The command is prefixed with the 'arg0:' to identify it has no parameters. The list of recognized arg0 commands is [listed](#arg-0-commands) above.

### Advanced Usage

    arg0:<command_name>[<message>];
    @arg0:<command_name>[<message>];

E.g.

    arg0:DSK1On[Liturgy On];

After the command a message can be included. This will only appear on the preview in Integrated Presenter.

## Arg 1 Command

Arg 1 commands take one parameters. They are executed sequentially in the order written.

### Basic Usage
    arg1:<command_name>(<param>);
    @arg1:<command_name>(<param>);

E.g.

    arg1:PresetSelect(1);

The command is prefixed with the 'arg1:' to identify it has no parameters. The list of recognized arg1 commands is [listed](#arg-1-commands) above.
In round brackets '()' the parameter is provided. It is either a number of string.

### Advanced Usage

    arg1:<command_name>(<param>)[<message>];
    @arg1:<command_name>(<param>)[<message>];

E.g.

    arg0:PresetSelect(1)[Preset Cam 1];

After the command a message can be included. This will only appear on the preview in Integrated Presenter.