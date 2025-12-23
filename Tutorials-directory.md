# Tutorials


***THIS IS ALL VERY MUCH IN PROGRESS!! PLEASE BEAR WITH ME AS I WORK TO FLESH THESE OUT MORE! FEEL FREE TO SHOOT ME A MESSAGE IF YOU HAVE SPECIFIC QUESTIONS!***


The following are a series of tutorials for developing different kinds of structures with the program. Not an exhaustive list by any means. In theory, this program can be used to create any multi-weft structure.

All of these tutorials assume you have some kind of raster image design program to facilitate the process, the tool does not have the ability to create images on its own. Photoshop works great, and so does the free web-based alternative [Photopea](https://www.photopea.com/). Ultimately if you are using this tool to build individual structures to apply to a larger image (like one typically does in developing TC2 files) you will need to use Photoshop, Photopea does not yet support patterns and pattern fills. These tutorials are going to assume you have a degree of knowledge in the use of Photoshop to create files for weaving on the TC2 including the use of patterns and pattern fills. In addition, it is assumes you know the process for final file prep for weaving including adding selvedges and image formatting. It will only go over aspect ratio correction as far as it pertains to the specific tutorials.

If you would like to contribute to the wiki with additional tutorials, let me know!

**IMPORTANT NOTE:** Do not download any of the images directly from this page, a lot of them have been scaled up to be visible on the page, and will not act properly if you attempt to use them as an actual structure image. Eventually (IN PROGRESS) there will be a folder of images mentioned in these tutorials available in the main tool repo.

**OTHER SLIGHTLY LESS IMPORTANT NOTE:** All the commands in this tutorial presume that you have the Python package installed and on your PATH, allowing you to execute the program from anywhere, if you don't, you will have to change your commands to execute the program from the standalone binary, see the comprehensive install instructions!

## Basic principles
I built this tool originally to correspond to the way that I visualize multi-weft structures. You will see the same basic sequence of steps in all of the following tutorials:

1. Build structures that individual wefts take
2. Interleave images so that those structures are happening simultaneously.

Several of the examples will go further than this, to build out different interactions of those structures. This is especially relevant in weft-backed weaves (different combinations of weft on the front of the cloth) and multi-layer weaves (which layers are in which order). But, the same steps can be conceptually applied to any multi-weft structure, just envision the interlacements, build them out, and then put them in order!


## Supplementary weft structures (Overshot, brocade, plus some bonuses)
Going off of the basic principles, we start by building the structres that our individual wefts take, then interleave those images based on how the structure works. We'll go through a couple examples for this.

### Overshot (Motifs/large images)
In standard overshot you have two wefts, a tabby weft and a supplementary pattern weft. Building the structure for our tabby weft is easy, it's just a 2p\*2px square (pictured here at several times the size, so you can actually see what I mean)

[tabby image]

Building our pattern weft image is a little more in depth, depending on the kinds of intelacements you'd like it to have. Standard overshot pattern weft, has three: Over, under, and tabby. We are essentially building out a profile drawdown for this pattern. In this example, I've used a Ralph Griswold draft from [Handweaving.net](https://handweaving.net/draft-detail/61442/circle-my-own-original-small-circles-sweden-2005), downloaded the .wif, and used [Softweave's .wif visualizer](https://softweave.com/software/wif-visualizer/) (an indispensable tool I use all the time in TC2 weaving) to get this image:

[overshot draft]

It is important to note, that while in typical drawdowns, the black pixels indicate weft going over warp, in TC2 drawdowns, the black pixel indicates a raised warp thread. So, if you want your actual weaving to look the same as it does in the drawdown you get from Handweaving or some other source, you have to invert your image. I did this quickly in Photopea:

[overshot invert]

We've completed step one of the basic outline, next is step two, to dictate how we want our two wefts to interlace. We know that they simply alternate. For every 1 pick of the supplemental warp draft, we need one pick of tabby. Our command for that would be as follows:

```bash
image-interlace composite tabby.png supplementalinvert.png --mode rows --output overshot.png
```

Replace the paths to the input images with the paths to them on your computer. I tend to make a new folder for each project I'm doing and just run all my terminal commands from within that folder so I don't have to use any long pathnames. We want the images to interleave by rows, so we use `--mode rows`. We then tell the program where we want to output the interleaved image. In this case, just the same directory we're executing the command in, in a file called `overshot.png`. In this case, I happen to know that the image we're interleaving into is 112px\*112px, so it's an even number, and the repeat size of the tabby file (2px\*2px) will line up cleanly. In this case, I am omitting the `--tile-mode` option because it defaults to `max`, which is the behavior I desire. If your image had an odd-numbered dimension, you might want to use `--tile-mode lcm` to ensure that the tabby pattern lined up at the edges of pattern repeats. Upon running the above command, the result is:

**A note on aspect ratio:** The methodology above assumes that your ppi:epi ratio is 2:1 (2 picks one of tabby, one of pattern, for every end, producing a squared version of the original motif). If you want to preserve the square ratio of your input motif, you may want to weave a sample, calculate the ratio, adjust your starting image accordingly, and then redo the compositing.

[overshot interlaced]

### Overshot (structures)
You can use the above method to create entire files at once with loom wide overshot images as demonstrated above, which is how I typically create my files. However, the program can also be used to create structures, to apply to images in the same way you might typically construct a TC2 file. In a similar way to the way you'd normally think about building structures in Photoshop, we have to think about the different interlacements that we'd like. Our base cloth is plain weave, so we can use the same tabby file we used earlier. For our supplemental weft it's: weft on top, weft under, and weft halftone. 

Over/under are simple to represent as white/black pixels respectively. If we're just using standard overshot interlacement rules, there's no additional tacking which can result in long floats, keep that in mind if you're doing full loom width patterns. Solid black and white pixels are built into the program. The halftone is not a full plain weave, but rather something that looks like this.

[**halftoneViewable**]

When composing our commands, we need to keep in mind the way that Photoshop treats patern fills. They are all aligned starting in (as far as I can tell) the bottom left corner, which is also the way that the program composites images. In a supplementary weft structre like overshot, we need to have all our tabby picks and our supplementary weft picks aligned across our structures. If they are, when you apply the patttern fills, all the picks will line up across your whole image. It does not matter which order you put them in, as long as it's consistent. For my purposes I'm always going to put tabby first.

For our supp. weft on top structure, we're going to use the following command. Remembering that our colors mean opposite things from a normal drawdown, we will use `white` to use a solid white image, representing warp ends left down. `white` generates a 1px\*1px white image, tiled to fill the size of the largest image in the `--tile-mode` selected, which we're leaving at the default `max` in this case by omitting the option altogether. We then want to composite our image by rows.

```bash
image-interlacement composite tabby.png white --output weftUp.png --mode rows
```
Resulting structure looks like this:

[**WEFT UP VIEWABLE**]

For our weft down, we do the same thing, but substituting `white` for `black` so that instead, the warp ends are raised.

```bash
image-interlacement composite tabby.png black --output weftDown.png --mode rows
```
Resulting structure looks like this:

[**WEFT DOWN VIEWABLE**]

For our halftone, we simply composite the supplemental weft halftone we made earlier with the same tabby we've been using. The tabby is 2px\*2px and the halftone is 2px\*1px so I know that they're going to tile into each other cleanly. In this case we can leave out `--tile-mode` again.

```bash
image-interlacement composite tabby.png halftone.png --output halftone.png --mode rows
```

Which results in a structure that looks like:
[**OVERSHOT HALFTONE  VIEWABLE**]

You can then take the output images, open them in Photoshop, save them as patterns, and apply them to images however you would normally! 

**A Note on aspect ratio:** Applying these patterns directly to an image with a square aspect ratio will not work, because in the structures the tabby weft and the supplemental weft take up the same amount of space, when in practice we know this is not true. You will have to figure out exactly how many ppi you get on your own personal TC2 overshot beat, and then readjust your starting image from there! If you've applied your patterns using pattern fill layers and masks (as opposed to direct pattern fills), you should be able to adjust the ratio of your starting image with no issues in pattern alignment!

### Weft Brocade (motifs)
Brocade structures are very similar to overshot, easier to create since they don't have a third interlacement, the supplemental weft simply goes over and under the base cloth. But, there's lots of options for experimentation here, I'll show some examples.

For a basic plain weave based brocade pattern, we'll start with the same tabby as overshot:

[TABBY IMAGE]

Then take the motif, or whatever we'd like to brocade as our second image. Remembering that the meaning of a black pixel is opposite in a traditional drawdown vs. a TC2 file, I've already inverted this image.

[BROCADE MOTIF]

Using the logic as for Overshot, we'll interlace the tabby structure with the brocade motif, using the following command. Again, I happen to know that my original motif is an even number wide.

```bash
image-interlacement composite tabby.png brocade.png --output out.png --mode rows
```

Which results in:

[**BROCADE INTERLEAVED **]

Same notes on aspect ratio from overshot apply.

### Weft Brocade (structures)

The structures for plain weave weft brocade without tacking are identical to the weft up and weft down structures from the [Overshot Structures](#overshot-structures) section, refer to that section for that explanation.

#### Different base cloth structure

It's really easy to do brocade over different base structures, simply replace the tabby in each other [Overshot Structures](#overshot-structures) commands. Theoretically you can make it whatever you'd like, the possibilities are endless. For instance, If I wanted to do a plain weft brocade over a 7-end satin ground cloth, we'd take our satin structure (which reminder, looks a little different because it's inverted for the TC2's drawdown style):

[**7 END SATIN VIEWABLE**]

To make your supplemental warp up and down commands composite the images with white and black, as follows:

```bash
image-interlacement composite 7endSatin.png black --output 7endSatinWeftDown.png --mode rows
```

Which results in:

[**7END SATIN UP VIEWABLE**]

And then for the weft up structure:

```bash
image-interlacement composite 7endSatin.png white --output 7endSatinWeftUp.png --mode rows
```

Which results in:

[**7 END SATIN DOWN**]

Save these images as structures, apply to images, adjust aspect ratio, enjoy! 

#### Tackdowns

The astute among us may have realized that if you are dealing with extremely large images, or wide swaths of the same color, you're going to have issues with really long floats. It's a particular look that one can go for, but there are a bunch of methods that you can use to tack down your ends. You can basically have them interlace in any structure that you'd like, it's just a matter of the look you're going for. For this example I'm going to use a big (14/1) twill pattern, I don't mind the look it gives weavings. The question you just have to ask yourself is which interlacements do you want your supplementary weft to have. In my case, I'd like it to be a 1/14 twill for when for floating on top of the cloth, and an even bigger (29/1) twill for when it's running along the back. You could just as easily use the same structure inverted for the two different interlacements, but it works just fine with two separate ones! In this case, the droopy long floats are not as large of an issue on the back of the cloth, so I opted for sparser tackdowns to disrupt the ground cloth as little as possible.

To create my "supplemental weft on top" structure I'm going to composite my ground cloth structure (tabby) with my supplemental weft one using this command. Note, for the first time I know my tabby isn't going to line up cleanly with my other structure, so i'm going to utilize `--tile-mode lcm` to tell the program I want it to tile out both structures till they line up on a full repeat.

```bash
image-interlacement composite tabby.png 14-1twill.png --output tabby14-1TwillWeftUp.png --tile-mode lcm --mode rows
```

Resulting in:

[**tabby14-1TwillWeftUp.png **]

Then we run the command for the other interlacement of the supplemental weft, using our 29/1 twill, this one doesn't need the `--tile-mode lcm` because the the tabby structure cleanly fits into the 30px\*30px twill structure. It never *hurts* to include the option, it's just not necessary. When the structures repeat cleanly into each other `max` and `lcm` have the same behavior.

```bash
image-interlacement composite tabby.png 29-1twill.png --output tabby29-1TwillWeftDown.png --mode rows
```

Resulting in:

[**tabby29-1TwillWeftDown.png**]

