# Tutorials
The following are a series of tutorials for developing different kinds of structures with the program. Not an exhaustive list by any means. In theory, this program can be used to create any multi-weft structure.

All of these tutorials assume you have some kind of raster image design program to facilitate the process, the tool does not have the ability to create images on its own. Photoshop works great, and so does the free web-based alternative [Photopea](https://www.photopea.com/). Ultimately if you are using this tool to build individual structures to apply to a larger image (like one typically does in developing TC2 files) you will need to use Photoshop, Photopea does not yet support patterns and pattern fills.

If you would like to contribute to the wiki with additional tutorials, let me know!

**IMPORTANT NOTE:** Do not download any of the images directly from this page, a lot of them have been scaled up to be visible on the page, and will not act properly if you attempt to use them as an actual structure image. Eventually (IN PROGRESS) there will be a folder of images mentioned in these tutorials available in the main tool repo.

## Basic principles
I built this tool originally to correspond to the way that I visualize multi-weft structures. You will see the same basic sequence of steps in all of the following tutorials:

1. Build structures that individual wefts take
2. Interleave images so that those structures are happening simultaneously.

Several of the examples will go further than this, to build out different interactions of those structures. This is especially relevant in weft-backed weaves (different combinations of weft on the front of the cloth) and multi-layer weaves (which layers are in which order). But, the same steps can be conceptually applied to any multi-weft structure, just envision the interlacements, build them out, and then put them in order!


## Supplementary weft structures (Overshot, brocade, plus some bonuses)
Going off of the basic principles, we start by building the structres that our individual wefts take, then interleave those images based on how the structure works. We'll go through a couple examples for this.

### Overshot
In standard overshot you have two wefts, a tabby weft and a supplementary pattern weft. Building the structure for our tabby weft is easy, it's just a 2px*2px square (pictured here at several times the size, so you can actually see what I mean)

![tabby drawdown](/img/tabby100px.png)

Building our pattern weft image is a little more in depth, depending on the kinds of intelacements you'd like it to have. Standard overshot pattern weft, has three: Over, under, and tabby. We are essentially building out a profile drawdown for this pattern. In this example, I've used a Ralph Griswold draft from [Handweaving.net](https://handweaving.net/draft-detail/61442/circle-my-own-original-small-circles-sweden-2005), downloaded the .wif, and used [Softweave's .wif visualizer](https://softweave.com/software/wif-visualizer/) (an indespensible tool I use all the time in TC2 weaving) to get this image:

![overshot profile draft](/img/overshotSupp.png)

It is important to note, that while in typical drawdowns, the black pixels indicate weft going over warp, in TC2 drawdowns, the black pixel indicates a raised warp thread. So, if you want your actual weaving to look the same as it does in the drawdown you get from Handweaving or some other source, you have to invert your image. I did this quickly in Photopea:

![overshot profile draft inverted](/img/overshotSuppInvert.png)

We've completed step one of the basic outline, next is step two, to dictate how we want our two wefts to interlace. We know that they simply alternate. For every 1 pick of the supplemental warp draft, we need one pick of tabby. Our command for that would be as follows:

```bash
image-interlace composite tabby.png supplementalinvert.png --mode rows --output overshot.png
```

Replace the paths to the input images with the paths to them on your computer. I tend to make a new folder for each project I'm doing and just run all my terminal commands from within that folder so I don't have to use any long pathnames. We want the images to interleave by rows, so we use `--mode rows`. We then tell the program where we want to output the interleaved image. In this case, just the same directory we're executing the command in, in a file called `overshot.png`. In this case, I happen to know that the image we're interleaving into is 112px*112px, so it's an even number, and the repeat size of the tabby file (2px\*2px) will line up cleanly. In this case, I am ommitting the `--tile-mode` option because it defaults to `max`, which is the behavior I desire. If your image had an odd-numbered dimension, you might want to use `--tile-mode lcm` to ensure that the tabby pattern lined up at the edges of pattern repeats. Upon running the above command, the result is:

![overshot tc2 draft](/img/overshot.png)

Something important to note, the program interlaces images from the top left corner, meaning that whichever image you list first, will be the first row in the top of the image. Keep in mind that the TC2 program reads files from the bottom up, this is important for shuttle order.  If you zoom in on the above image you will see the bottom row of the image (the one the TC2 program will read first) is actually a pattern weft row, despite the tabby being the first image in the command. You can theoretically just rotate your output images 180º if you'd like and weave your whole file from the top down if you want the order to match the command. This is a weird quirk of this program I haven't been able to work out yet, but doesn't pose too much of an issue. The behavior is consistent so all of your structures will work together, just in the reverse order you man expect. You should always weave a little test, to confirm shuttle order!

### Brocade (motifs)
Brocade structures are very similar to overshot, easier to create since they don't have a third interlacement, the supplemental weft simply goes over and under the base cloth. But, there's lots of options for experimentation here, I'll show some examples.

For a basic plain weave based brocade pattern, we'll start with the same tabby as overshot:

[TABBY IMAGE]

Then take the motif, or whatever we'd like to brocade as our second image. Remembering that the meaning of a black pixel is opposite in a traditional drawdown vs. a TC2 file, I've already inverted this image.

[BROCADE MOTIF]

Using the logic as for Overshot, we'll interlace the tabby structure with the brocade motif, using the following command. Again, I happen to know that my original motif is an even number wide.

```bash
image-interlacement composite tabby.png brocade.png --output out.png --mode rows
```

(**IN PROGRESS**)


