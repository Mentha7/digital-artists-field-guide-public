# Chapter 1: A Finite Machine Sees an Infinite World

```text
╔════════════════════════════════════════════════════╗
║                                                    ║
║      🌍 How Does a Continuous World Fit            ║
║         Inside a Finite Grid?                      ║
║                                                    ║
╚════════════════════════════════════════════════════╝
```

The world feels seamless. The sky darkens without visible bands. Rivers do not flow in steps. A finger moving across paper does not jump from frame to frame.

But where does that sense of continuity come from? Is the world itself continuous, or does it simply look that way at the scale of human perception? Changes too small for our eyes and too quick for our minds blend into one unbroken stream.

Physics has not settled whether reality remains continuous all the way down or whether some smallest, still-unknown scale lies underneath it. Computers are easier to pin down. Memory is limited. Processing takes time. Every number has finite precision. Whatever the physical world may be, a computer trying to picture it runs into a practical question:

> How can a finite machine hold a world that appears continuous and infinitely divisible?

It cannot record every position, every color, and every instant. It has to choose a scale, take samples, and turn an inexhaustible world into a finite set of values it can store and work with. Pixels begin with that compromise.

Imagine a painter talking to a computer that understands numbers but nothing else:

```text
👩 Draw me a cat.

🖥️ What is a cat?

👩 Then draw a circle.

🖥️ What is a circle?

👩 ...a line?

🖥️ What counts as a line?
```

The computer has no built-in idea of cats, trees, skies, or circles. Before it can pick up a brush, it needs a way to turn an image into finite data.

---

## The World Does Not Come with a Grid

A gradient across the sky looks continuous:

```text
blue~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~orange
```

A mathematical line looks just as smooth, and it can be divided forever:

```text
──────────────────────────────────────
```

Place a new point between two others, and there is still room for another:

```text
●────────●

●────●────●

●──●──●──●──●

...there is no natural place to stop.
```

### First Attempt: Save Every Point

The obvious plan is to trace the shape and record every point along it.

```text
Lower precision:   ●────●────●

Higher precision:  ●─●─●─●─●─●

Higher still:      ●●●●●●●●●●●●

Keep going:        ........................
```

The trouble is that “every point” has no end. Each increase in precision creates more data, and every remaining gap can be divided again. A computer that tried to store every possible position would need infinite memory:

```text
Continuous world
       │
       ▼
∞ positions × ∞ possible values
       │
       ▼
🖥️ I can't store all of that...
```

### Second Attempt: Save Only a Few Points

If we cannot keep every point, perhaps we can choose a handful. We can—but a new question appears immediately: which ones?

```text
The original change

~~~~~~╲____╱~~~~~~

Only a few records remain

●      ●      ●
```

The computer has no idea what happened between those three samples. It can only connect them, estimate the missing values, or leave the gaps alone. The impossible demand—“store the whole world”—has turned into a more useful question:

> How far apart are we willing to place our observations?

This may look like a retreat, but it is the move that makes digital images possible. Instead of chasing impossible completeness, the computer adopts a finite, regular, repeatable way of looking.

---

## The Great Compromise: Choose a Grid

Suppose we ask the computer to draw a full moon. It cannot list the infinitely many points along the moon's smooth edge. Instead, we can lay a grid over the scene and ask a smaller question:

> What value should we record in each region of this grid?

```text
REAL WORLD

                    🌕
            A smooth edge, no grid

                     ↓

          Divide the image and sample it

                     ↓

                DIGITAL IMAGE

               XXXXXOOOOOOOXXXXX
               XXXOOOOOOOOOOOXXX
               XXOOOOOOOOOOOOOXX
               XOOOOOOOOOOOOOOOX
               XOOOOOOOOOOOOOOOX
               XXOOOOOOOOOOOOOXX
               XXXOOOOOOOOOOOXXX
               XXXXXOOOOOOOXXXXX

                X = sky value
                O = moon value
```

The moon's smooth outline has become a pattern on a finite grid. The computer does not need to understand *moon* or *circle*. It needs a table:

```text
position (x, y)  →  value at that position
```

A real image file does not store `X`, `O`, *night*, or *moon*. It stores numbers: perhaps a grayscale value, a palette index, RGB values, or some other representation defined by the image format. Continuous-looking color must make a compromise too. It becomes a finite set of values the computer can write down.

The moon diagram is deliberately simple. Cameras, scanners, and rendering systems do not always read one infinitesimal point at the center of every cell. They may measure an area, combine several samples, or filter the image before deciding what to store. The central bargain remains the same: each location can keep only a finite amount of information.

A cat also stops being a “cat.” It becomes a pattern of values across the grid:

```text
□□■■□□□□□□□□■■□□
□■■■■□□□□□□■■■■□
■■■■■■□□□□■■■■■■
■■■■■■■■■■■■■■■■
■■■■□□■■■■□□■■■■
■■■■□□■■■■□□■■■■
■■■■■■■■■■■■■■■■
■■■■■■■□□■■■■■■■
□■■■■■■■■■■■■■■□
□□■■■■■■■■■■■■□□
□□□■■■■■■■■■■□□□
□□□□■■■■■■■■□□□□
```

```text
🖥️ I don't know what a cat is.

   But I know this:
   row three, cell two is black,
   and so is cell three...
```

That is the essential idea behind pixels: do not try to preserve an inexhaustible continuous whole. Record finite values at finite locations.

---

## What Is a Pixel, Really?

The word *pixel* comes from **picture element**:

```text
picture + element
pix     + el
```

We often talk about pixels as “little squares.” Raster images are usually arranged in tidy rows and columns, and image editors often reveal those rows as blocks when we zoom in. More precisely, a pixel is a sample location in a digital image together with the value associated with that location.

```text
A simplified RGB pixel

┌──────────────────┐
│ Position: x, y   │
│ Values: R, G, B  │
└──────────────────┘
```

Not every pixel stores RGB:

```text
Grayscale image   → one brightness value
Indexed image     → one palette index
RGB image         → red, green, and blue values
Image with alpha  → color plus transparency information
```

That final case points toward Chapter 3. If a pixel needs to say not only *what color am I?* but also *how visible am I?*, the computer needs one more kind of information.

### Image Pixels, Display Pixels, and Sensor Sites Are Not the Same Thing

We blur these ideas together in everyday speech, but they do different jobs:

```text
IMAGE PIXEL
    A location and value inside a digital image

DISPLAY PIXEL
    A physical, addressable unit on a screen
    It may contain subpixels arranged in different ways

SENSOR SITE
    A physical location that measures incoming light
    The final image color may be reconstructed and processed
```

When you magnify a file and see a grid of colored blocks, you are looking at one way the software has chosen to display the samples. You are not discovering tiny geometric tiles hidden inside the file. A pixel is closer to an address and a record than to a permanently shaped piece of colored glass.

---

## Why Rectangular Grids?

Nothing in nature requires image samples to sit on a square grid. We could arrange them as triangles, hexagons, or irregular points:

```text
Triangular grid:  △▽△▽△▽

Hexagonal grid:    ⬡ ⬡ ⬡
                    ⬡ ⬡ ⬡
```

Regular rectangular grids are wonderfully convenient for computers:

```text
┌────────────┬────────────────────────────────┐
│ Layout     │ Rows and columns line up       │
├────────────┼────────────────────────────────┤
│ Addressing │ One (x, y) pair finds a sample │
├────────────┼────────────────────────────────┤
│ Memory     │ Fits naturally in a 2D array   │
├────────────┼────────────────────────────────┤
│ Processing │ Neighboring samples are easy   │
│            │ to locate and compare          │
├────────────┼────────────────────────────────┤
│ I/O        │ Easy to read and write one row │
│            │ at a time                      │
└────────────┴────────────────────────────────┘
```

The familiar grid is not nature's official answer to digital imaging. It is an extraordinarily useful engineering choice—one that lets position, memory, and computation share the same orderly structure.

---

## 📜 A Baby Photo, 176 × 176 Pixels

In 1957, Russell Kirsch and his colleagues at the U.S. National Bureau of Standards—now NIST—set out to make the SEAC computer read a photograph. Using a rotating-drum scanner, they converted a small picture of a baby into a `176 × 176` digital image.

```text
A photograph on paper
          ↓
A rotating-drum scanner reads light and dark
          ↓
176 × 176 positions
          ↓
Numbers SEAC can process
```

The baby was Kirsch's three-month-old son, Walden. There is something both charming and revealing about that choice. One of the earliest landmarks in digital imaging did not begin with a perfect calibration chart. It began with someone wondering whether a computer could see a familiar face.

This is not a tidy origin story in which one person suddenly invents pixels on a single afternoon. Digital imaging grew where scanning, television, communications, printing, computer memory, and mathematics met. But the Walden image makes the conceptual shift wonderfully concrete: a photograph could be divided into finite locations and handed to a general-purpose digital computer.

Decades later, Kirsch revisited the limitations of the square-pixel grid and experimented with variable shapes while reprocessing that early image. An engineering choice can change the world and still not be the only possible way to divide it.

---

## 🧮 Math Playground: Sampling and Resolution

We can imagine a continuous image as a function:

```text
I(x, y)
```

It tells us what image information exists at the position `(x, y)`. A computer cannot store the value for every possible `x` and `y`. In the simplest model, it takes samples at regular positions:

```text
P[i, j] = I(iΔx, jΔy)
```

where:

```text
Δx = horizontal distance between samples
Δy = vertical distance between samples
```

Smaller intervals place more pixels into the same physical span:

```text
Sparse sampling                    Dense sampling

●       ●       ●                  ● ● ● ● ● ● ● ●

larger Δx                          smaller Δx
fewer records                      finer changes can be captured
```

Doubling an image's width does not merely double the number of pixels. A two-dimensional image grows in both directions:

```text
16 × 16 =   256 pixels
32 × 32 = 1,024 pixels
64 × 64 = 4,096 pixels
```

Double both width and height, and the pixel count becomes four times larger. Canvas memory and processing work tend to grow with it. Actual file size also depends on bit depth, layers, compression, and the file format.

### Space Is Finite—and So Is Color

The grid answers *where do we record something?* The computer must still decide *how many different values can each location hold?*

```text
SPATIAL SAMPLING
continuous position → finite grid

QUANTIZATION
continuous-looking light and color → finite values
```

A digital image therefore makes two related compromises. It divides space into finite locations, then describes each location with finite numbers. This chapter concentrates on the first decision. Later chapters on light and color will return to the second.

---

## Sampling Can Invent Details That Were Never There

When sampling is too sparse, we expect fine detail to disappear. Sometimes the result is stranger. The image does not merely become a blurrier truth; it develops a pattern that was never present in the original.

Imagine a row of very fine black-and-white stripes:

```text
The original stripes

│ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │

Every sample happens to land on black

●   ●   ●   ●   ●   ●   ●   ●

The recorded result

███████████████████████████████
```

Shift the sampling grid by a tiny amount, and the samples may land in the white gaps instead. The same original stripes could appear solid black, solid white, broken, or crossed by a slow wave.

This is **aliasing**: detail that changes too quickly for the sampling grid can masquerade as a slower, different pattern. Stair-stepped edges, rippling fabric in a photograph, broken distant railings, and flickering fine lines can all be forms of aliasing.

```text
A broad wave that does not exist in the original

~~~~~~~~~~~~~~~~~~~~~~~~

may come from

fine repeated detail × sampling grid
```

Those broad interference patterns are often called **moiré**. Moiré can also appear when two fine physical patterns overlap. In digital imaging, woven fabric, screens, and repetitive architecture are common places for a scene's detail to collide with the camera's sampling grid.

This is one reason **anti-aliasing** exists. Before the image settles onto a finite grid, the system tries to account for what happens across a pixel's area instead of asking only whether one ideal point is black or white.

Anti-aliasing does not turn Raster into Vector, and it cannot recover source information that has already disappeared. It simply tries to represent edges and fine detail more sensibly at a finite resolution.

---

## 🧪 Try It: Make Your Camera See a Pattern That Is Not There

You do not need specialized software for this experiment. You need a phone and something covered in fine, repeating detail, such as:

- a pinstriped shirt;
- mesh, window blinds, or a woven basket;
- a dense field of parallel lines displayed on a monitor;
- a sheet of closely spaced black lines you draw yourself.

### Step 1: Change the Distance

Open the camera and fill part of the frame with the pattern. Move closer, then slowly back away. Watch the live preview as well as the finished photo.

You may see a progression like this:

```text
The fine lines are still clear
             ↓
Some lines flicker or merge
             ↓
Broad waves appear
             ↓
The original lines nearly disappear
```

### Step 2: Rotate Slightly

Keep roughly the same distance and turn either the phone or the patterned object by a few degrees. Does the false wave change direction, grow wider, or vanish all at once?

### Step 3: Compare Two Photos

Take one photo while the fine detail is still clear and another where the false pattern is strongest. Place them side by side and ask:

- Did the lines on the physical object actually become wider?
- What changed: the object, or its relationship to the sampling grid?
- Which photograph contains the more dramatic pattern—and which is less faithful to the original?

This is not a complete measurement of a camera pipeline. A phone also involves optics, sensor sampling, demosaicing, sharpening, and compression. The experiment is useful because it makes one idea visible:

> Recording less does not always mean seeing less. Sometimes it means seeing something that was never there.

---

## 📦 Engineering Note: What Does the Computer Store?

Cameras, scanners, and painting apps all produce Raster images, but they arrive at their pixels by different routes:

```text
CAMERA
light from the world → lens → sensing and processing → image pixels

SCANNER
light reflected by paper → row-by-row reading → image pixels

PAINTING APP
stylus input → brush calculation → changed canvas pixels
```

PNG, for example, defines an image conceptually as a rectangular array of pixels. Pixels run from left to right across a scanline, and scanlines run from top to bottom. The file is filtered, compressed, and encoded, but a decoder can reconstruct that regular two-dimensional array.

```text
          x →
      0   1   2   3

y 0  RGB RGB RGB RGB
↓ 1  RGB RGB RGB RGB
  2  RGB RGB RGB RGB
```

When you paint a stroke in Procreate or Photoshop, the app determines which locations the brush covers and recalculates their values. A soft brush may alter edge pixels only slightly. A textured brush may skip some locations. A blending brush may read colors already present in the neighborhood before writing new ones.

The computer still does not need to know whether you are painting a cloud, a drinking glass, or an orange. It needs a rule for updating a set of locations.

### Where Do the New Pixels Come From When We Enlarge an Image?

Suppose the original contains only three pixels:

```text
■ □ ■
```

To display it at a larger size, the software must decide how to fill more screen locations.

```text
NEAREST-NEIGHBOR

■■  □□  ■■
■■  □□  ■■

Hard edges remain; each source pixel expands


SMOOTH INTERPOLATION

▓▒░▒▓

New transitions are calculated between known values
```

Neither method rediscovers detail that the original never captured. Nearest-neighbor makes the grid explicit. Smooth interpolation estimates how the values might transition. The right choice depends on whether you are enlarging a photograph, pixel art, an icon, or a texture.

---

## 🎨 Art Project: Record Six Moments Through One Window with 24 Color Blocks

This chapter began by asking whether the world is truly continuous. Now we will sample not only space, but time.

Choose a window you can return to throughout one day. It might look onto a street, a tree, rooftops, or a balcony. You can also keep part of the interior in view: the edge of a desk, a houseplant, a curtain. You are not going to paint a tiny landscape. Instead, you will observe the view six times and keep four representative colors from each moment.

### Constraints

```text
Viewpoint:     the same window, from the same position
Observations:  6 moments
Spatial zones: 4 fixed areas
Final piece:   6 × 4, for a total of 24 color blocks
Materials:     digital color, colored pencil, watercolor, or cut paper
Rule:          one flat color per block; no gradients
```

### Step 1: Choose Four Areas to Observe

Do not pick colors yet. First divide the view into four locations that will remain consistent throughout the day. For example:

```text
A  sky or a distant wall
B  rooftop, treetop, or building
C  window frame or nearby plant
D  tabletop, floor, or foreground object
```

The zones do not need to be equal in size. Consistency matters more than symmetry.

### Step 2: Choose Six Times

You can use regular intervals, or let the observations follow your day: waking up, breakfast, noon, afternoon, before dinner, and evening. Write down each time and return to roughly the same position.

```text
time →   08   10   12   14   16   18

A        □    □    □    □    □    □
B        □    □    □    □    □    □
C        □    □    □    □    □    □
D        □    □    □    □    □    □
```

### Step 3: Keep One Color From Each Area

Each zone may contain dozens of colors. Do not hunt for one mathematically “correct” average. Ask instead:

> Which color best represents how I notice this part of the view right now?

You might choose the color that covers the largest area, the brightest color, or the one your eye notices first. Write down the rule you choose and try to use it consistently.

### Step 4: Arrange the 24 Decisions

Place each observation in a column and the four spatial zones in rows. The result may not look like a window anymore. It may look more like a tiny score written in color:

```text
Space runs from top to bottom
Time moves from left to right

One location changing over time → a horizontal rhythm
One moment layered in space      → a vertical relationship
```

### Step 5: List What the Work Left Out

Beside the finished piece, write down at least five things that disappeared: wind, the shape of a cloud, a passing car, light flashing on a leaf, the mood you were in while looking.

Then ask:

- Which changes survived in the 24 color blocks?
- What happened between the six observations and vanished completely?
- Would 48 blocks make the work more truthful, or merely busier?
- If you could keep only 6 blocks, would you sacrifice space or time?

This project is not trying to prove that the world is secretly made of pixels. It asks us to feel something more modest and more useful: every record contains a choice. What survives depends on the scale of observation, the moments we sample, and what the artist decides is worth keeping.

---

## 🎨 A Note for Artists

- **Begin with the destination.** A social-media avatar, an A4 print, a projection, and a building-size banner need very different pixel dimensions. A larger canvas is not automatically more professional. The useful size is the one that fits the work.
- **A larger display is not the same as more detail.** Software can generate more pixels, but it cannot know what an uncaptured eyelash, paper fiber, or leaf actually looked like.
- **Downscaling needs judgment too.** Fine lines, tight textures, and tiny type can merge or alias when reduced. Check important artwork at its final size, not only while zoomed in.
- **Keep a strong master file.** It is easy to make smaller derivatives. Truly recovering discarded detail is much harder. Export copies for different uses instead of repeatedly overwriting the only original.
- **Raster excels at specific surfaces.** Photographs, watercolor granulation, smoke, skin, paper, and natural light are full of local variation. Raster is not an inferior language. It preserves a different kind of information.
- **Turn the constraint into a decision.** Low resolution does not have to be a flaw. It can push you to reduce the palette, strengthen a silhouette, and decide what the image cannot afford to lose.

Traditional media have scales of their own. Rough paper swallows extremely fine pencil lines. Screen mesh affects a printed ink layer. Mosaic artists have to organize a shape from finite pieces of stone. A digital canvas turns that material limit into a grid we can count.

---

## ⚠ Common Misconceptions

- **Misconception: A pixel is a little square on a screen.**  
  More precisely, an image pixel is a sample location and its value. A square grid is a common arrangement and a useful display model. Physical display pixels may have their own subpixel structures.

- **Misconception: Higher resolution always means better image quality.**  
  Resolution tells us how many sample locations an image contains. Quality also depends on the source, optics or scanning, bit depth, compression, processing, and final viewing size.

- **Misconception: Giving a small image larger pixel dimensions restores detail.**  
  Interpolation can make an edge look smoother and create more cells, but it cannot know what the original capture failed to record.

- **Misconception: Every pixel stores one RGB color.**  
  Different image formats can represent grayscale, palette indices, RGB, and other information. Chapter 3 will add Alpha to the picture.

- **Misconception: Once Vector exists, Raster becomes obsolete.**  
  Vector is excellent at storing structures that can be regenerated. Raster is excellent at storing complex surfaces and specific states. They solve different problems and often work together in the same artwork.

- **Misconception: Undersampling only makes an image blurry.**  
  It can also produce jagged edges, moiré, flicker, or broad stripes that were never present. Missing information can become false information.

---

## 🦋 Morpho Observation

Pixels point toward an idea much larger than digital images:

```text
Continuous experience
        │
        ▼
Choose a scale of observation
        │
        ▼
Keep a finite set of samples
        │
        ▼
Begin to record, compare, and calculate
```

Sound becomes samples in time. Maps become coordinates and grids. Weather stations record temperature at a finite number of locations. A botanist cannot carry an entire forest back to the studio, either. They keep a location, a time, a handful of leaves, a soil sample, and notes about the weather.

None of these records is the world itself. They are closer to pages in a field notebook. By leaving almost everything behind, they make a few relationships visible for the first time.

```text
AN ENTIRE FOREST                  ONE FIELD NOTE

wind, scent, humidity,            site: A3
uncountable leaves,         →      time: 09:20
continuous change                  leaves: 6
impossible to carry home           color levels: 4
```

Change the scale of observation and the “object” changes too. From far away, a city becomes blocks of color. Move closer and the blocks become streets, windows, and people. Under a microscope, a smooth leaf becomes cells, pores, and fibers.

No single scale is automatically the whole truth. A city map does not deceive us because it leaves out door handles. A microscopic image of a leaf is not inherently more advanced. It answers a different question.

Pixels give a finite machine a gridded field notebook for the visible world. Every cell says:

> I cannot preserve everything, but I can tell you clearly what I observed, where I observed it, and at what scale.

The analogy has limits. Image pixels follow explicit data structures. Human attention and memory are shaped by language, emotion, experience, and desire. They are not the same mechanism. What they share is the unavoidable choice: when we cannot keep the whole world, what is worth keeping?

---

## 🌱 What We Actually Learned

```text
Pixels are not tiny squares built into the world.

They are a scale of observation chosen by a finite machine:
finite values recorded at finite locations.

Denser sampling can preserve finer detail,
but adding more cells cannot restore information
that was never recorded.
```

Pixels let a computer preserve photographs, brushstrokes, paper grain, and light. The bargain also ties the image to a finite grid. When the grid is dense enough, we almost forget it is there. Magnify the image far enough, and the staircase returns.

Chapter 2 begins with the problem those steps leave behind:

> Can we describe a curve without storing every pixel along it—and still recreate a smooth edge at any size?

---

## References

- [NIST — First Digital Image](https://www.nist.gov/mathematics-statistics/first-digital-image)
- [Russell A. Kirsch et al., “Experiments in Processing Pictorial Information with a Digital Computer,” 1957](https://www.nist.gov/publications/experiments-processing-pictorial-information-digital-computer)
- [Russell A. Kirsch, “SEAC and the Start of Image Processing at the National Bureau of Standards,” 2010](https://nvlpubs.nist.gov/nistpubs/jres/115/3/V115.N03.A03.pdf)
- [W3C — PNG Specification: Image Layout](https://www.w3.org/TR/REC-png.pdf)
- [Library of Congress — Basic Digital Imaging Glossary](https://www.loc.gov/preservation/resources/rt/guide/guid_d.html)
- [Alvy Ray Smith — “A Pixel Is Not a Little Square,” 1995](https://alvyray.com/Memos/MemosCG.htm)
- [MIT OpenCourseWare — Sampling, Aliasing, and Mipmaps](https://ocw.mit.edu/courses/6-837-computer-graphics-fall-2012/resources/mit6_837f12_lec17/)
- [Stanford CS 248 — Sampling Theory and Aliasing](https://graphics.stanford.edu/courses/cs248-01/samp/samp1.html)
- [MDN — `image-rendering`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/image-rendering)
