# Chapter 2: Store the Rule, Not the Result


```text
╔════════════════════════════════════════════════════╗
║                                                    ║
║      🌿 Can a curve exist without saving           ║
║         every point along it?                      ║
║                                                    ║
╚════════════════════════════════════════════════════╝
```

In Chapter 1, the computer made a practical bargain with a continuous-looking world. It placed a finite sampling grid over light and color, turning photographs, watercolor blooms, and paper grain into values it could store and calculate. Pixels solved an enormous problem—but the grid left fingerprints along every edge.

That is rarely a disaster for clouds, skin, smoke, or scattered pigment. Their richness lives in small, irregular changes. A leaf silhouette asks for something different. So does a typeface, or a logo that must work on a business card and the side of a building. We want a clean edge that remains easy to reshape, no matter how large the artwork becomes.

The question has changed. We are no longer asking only how to record the colors and shapes we can see. We are asking:

> Can we describe a curve without storing every point on it—and recreate the whole curve whenever we need it?

---

## The Staircase Pixels Leave Behind

A mathematical diagonal or arc can pass smoothly through any position. A raster image has to assign that edge to a finite grid.

```text
The edge we want

\

The edge on a pixel grid

■
  ■
    ■
      ■
```

At a normal viewing size, the steps may be too small to notice. Magnify the image and the grid reveals itself. We usually call this jagged appearance **aliasing**. More precisely, stair-stepped edges are one visible form of aliasing caused by insufficient spatial sampling.

### First Attempt: Add More Pixels

The most obvious fix is higher resolution. Smaller cells make smaller steps.

```text
Coarser grid                 Finer grid

■                            ■
  ■                           ■
    ■                          ■
      ■                         ■
                                  ■
```

This works, but only up to a new magnification. As long as the image contains a fixed number of pixels, zooming in far enough will eventually expose them.

### Second Attempt: Save More Points

Perhaps we could approximate the curve with points, then connect them with short straight segments:

```text
Fewer points

●────●────●────●

More points

●─●─●─●─●─●─●─●─●─●
```

More points make the polyline look more like a curve. They also give the file more coordinates to store, the artist more nodes to manage, and every local edit more chances to introduce an accidental bump.

We have arrived at the same trap we met in Chapter 1: we keep adding finite data to describe something that can always be divided again. There is no natural place to stop.

The escape is a change in what we choose to save:

> Do not store every point on the curve. Store a rule that can generate the curve.

---

## A Straight Line Already Knows the Trick

We never need to save every position along a straight line. Give the computer a start point `P0` and an end point `P1`, and it can calculate any position between them.

```text
P0 ●────────────────────────● P1

   start                    end
```

As the parameter `t` moves from `0` to `1`, the point travels from `P0` to `P1`:

```text
L(t) = (1 - t)P0 + tP1

0 ≤ t ≤ 1
```

This is **linear interpolation**. The intuition is wonderfully ordinary: `t` tells us how far we have traveled from the start toward the end.

```text
t = 0          t = 0.5          t = 1

●──────────────●──────────────●
P0                            P1
```

Two endpoints are enough for a line because a line has no further question about how to bend. A curve needs more information. It needs to know not only where it begins and ends, but which way it should leave the beginning and how it should approach the end.

---

## Teaching a Curve to Bend

One of the most useful forms in vector drawing is the **cubic Bézier curve**. A single segment is controlled by four points:

```text
P0 = start point
P1 = first control point
P2 = second control point
P3 = end point
```

```text
           ○ P1              P2 ○
          ╱                      ╲
P0 ●────╯        Bézier            ╰────● P3
```

The curve passes through `P0` and `P3`. It usually does not pass through `P1` or `P2`. Those two control points act more like directional pulls:

- `P1` shapes the way the curve leaves the start;
- `P2` shapes the way it arrives at the end;
- moving a control point farther from its endpoint usually gives that pull more influence.

In Illustrator and similar drawing tools, the endpoints appear as **anchor points**. Handles extending from an anchor point toward the control points let us edit the curve. Dragging a handle does not push one pixel into place. It changes the conditions from which the whole segment will be recalculated.

```text
Move a control point
          ↓
Change the direction and strength of the bend
          ↓
Recalculate the entire curve
```

Four points are not a universal law for every Bézier curve. Linear, quadratic, cubic, and higher-degree Bézier curves use different numbers of control points. We are concentrating on the four-point cubic form because it appears throughout vector drawing, SVG, and font outlines.

---

## 🧮 Math Playground: How Four Points Become a Curve

The equation for a cubic Bézier curve is:

```text
B(t) = (1-t)³P0
     + 3(1-t)²tP1
     + 3(1-t)t²P2
     + t³P3

0 ≤ t ≤ 1
```

There is no need to memorize it yet. The important idea is that, as `t` travels from `0` to `1`, influence passes gradually from one end of the curve to the other.

```text
t near 0                         t near 1

P0 has the strongest influence   P3 has the strongest influence
P1 guides the departure          P2 guides the arrival
```

At the midpoint, `t = 0.5`, the four weights are:

```text
P0  1/8   █
P1  3/8   ███
P2  3/8   ███
P3  1/8   █
```

The weights always add up to `1`. Every point on the curve can therefore be understood as a changing blend of the four control points.

### The De Casteljau Algorithm: Finding a Curve With Straight Lines

There is another way to see the same mathematics—one that uses nothing more mysterious than repeated linear interpolation.

```text
First round

P0────P1      P1────P2      P2────P3
   ↓ t           ↓ t           ↓ t
   A             B             C

Second round

      A────B          B────C
         ↓ t             ↓ t
         D               E

Third round

              D────E
                 ↓ t
                B(t)
```

Choose one value of `t`. Take the same proportional step along each line, three rounds in a row, and the final point is `B(t)`, a point on the curve. Let `t` sweep from `0` to `1`, and the complete Bézier curve emerges.

This construction is known as the **de Casteljau algorithm**. It exposes something beautiful beneath the formula: a sophisticated curve can grow, layer by layer, from the simplest motion between two points.

---

## 📜 Two Roads Behind One Name

The Bézier curve was not the sudden invention of one solitary genius. In the middle of the twentieth century, carmakers were beginning to use computers and numerically controlled machinery to design, lay out, and manufacture car bodies. Engineers needed mathematics that could describe smooth surfaces while remaining practical to edit and fabricate.

At Citroën, Paul de Casteljau developed a method based on control points and recursive interpolation. Much of his work remained inside the company for years, so it did not circulate widely at first. At Renault, Pierre Bézier advanced related methods for automobile design and brought them into public view through papers and international exchange in the late 1960s. The curve came to carry Bézier's name; the recursive construction kept de Casteljau's.

The story is a useful warning against tidy invention myths. Mathematics, industrial production, corporate secrecy, and public communication all helped determine which ideas—and which names—became visible.

---

## What Does a Vector File Actually Store?

We can begin with a deliberately simplified contrast:

```text
Raster

sample positions + color values
               ↓
a result on a fixed grid

────────────────────────────────

Vector

paths + control points + fills + strokes
                  ↓
rules for generating geometry
```

That is what the chapter title means by storing the rule rather than the result. It is a useful model, not an absolute division. Raster documents may preserve layers and other editing information. Vector files may contain photographs, textures, or raster effects.

### Why Does Vector Artwork Stay Sharp When It Grows?

Vector software is not stretching a finished, low-resolution image. It evaluates the path again at the new size, then converts the result into the pixels required by the screen, export, or output device.

```text
Paths and control points
          ↓
Evaluate at the target size
          ↓
Rasterize
          ↓
Pixels for this particular output
```

So “vector has no pixels” is not quite right. The geometric description is not tied to one fixed pixel grid, which means software can generate a new raster result whenever the output size changes.

A screen still lights pixels. A printer and an exported image still have finite precision. When people say vector artwork scales infinitely, they mean that the geometry is resolution-independent in practice—not that any physical device has infinite detail.

---

## Raster and Vector Are Not Rivals

The physical world is neither raster nor vector. These are two ways of representing and making images, each designed to preserve a different kind of information.

```text
Often suited to raster             Often suited to vector

photographs                         logos
watercolor blooms                   type outlines
paper textures                      icons
smoke and clouds                    cutting paths
complex light                       clean geometric forms
```

Many strong workflows use both. An artist might build a logo, typography, and scalable structure as vectors, then add paper grain, light, or hand-drawn marks in raster form. Or they might scan a traditional painting and add vector type and cutting guides afterward.

The choice is not about which medium is more advanced. It is about what matters most right now: the complexity of a particular surface, or a structure that can be generated again.

---

## 🕹️ When Pixels Become the Style

So far, jagged edges have appeared as a limitation: the pixel grid showing through when a raster image grows. Pixel artists make a different choice. They do not hide the grid. They treat it as a visual language.

Most raster images want their pixels to disappear:

```text
Smaller pixels
      ↓
Smoother-looking edges
      ↓
The viewer forgets the grid
```

Pixel art reverses that direction:

```text
Keep the grid visible
        ↓
Place every pixel deliberately
        ↓
Turn limited resolution into style
```

A curve in pixel art is not trying to become mathematically smooth. The artist designs the rhythm of its steps so that the eye reads a convincing arc inside a finite grid.

```text
Uneven steps                 Controlled rhythm

■■                           ■■■
  ■                            ■■
   ■                             ■■
     ■                             ■
      ■                             ■
```

The goal is not to eliminate the staircase. It is to control the length, direction, and change of each step. A contour with random jumps may look lumpy. A contour with a clear rhythm can become a circle, a rounded case, a hand, or a moving figure in the viewer's mind.

That is why pixel art is not simply a photograph reduced in size or an image covered with a mosaic effect. Automatic reduction mostly discards information. Pixel art asks the artist to decide again:

- which contours must survive;
- which details can disappear;
- whether a pixel is carrying shape, light, or material;
- how a limited palette will create depth;
- where an edge should stay crisp and where a transition color is useful.

```text
Ordinary image reduction

complex image
     ↓ automatic sampling
low-resolution result with lost detail

Pixel art

clear intention
     ↓ deliberate placement
an image designed for a finite grid
```

Some pixel art uses carefully chosen intermediate colors for **anti-aliasing**. Other styles keep every edge completely hard. Either can work when the pixels follow a consistent visual logic.

Displaying the result requires care as well. Smooth scaling invents blended colors between neighboring pixels and softens the grid. Enlarging by an integer multiple with **nearest-neighbor** scaling expands every source pixel into an equal block without creating new transition colors.

```text
Source pixels

■ □ ■

Smooth scaling
▓▒░▒▓     extra transitions appear

Nearest-neighbor scaling
■■  □□  ■■
■■  □□  ■■
```

Pixel art reveals another possibility within raster graphics: a technical constraint can become the material of a style.

### 🎨 Pixel Art Project: Design a 32 × 32 px Vintage Radio

Create a `32 × 32 px` canvas and design a vintage radio with an antenna, tuning window, and speaker. The goal is not to squeeze in every component. It is to discover which structures make the object recognizable on a very small grid.

#### Constraints

```text
Canvas:    32 × 32 px
Colors:    no more than 5
Tool:      1 px pencil at 100% opacity
Scaling:   nearest-neighbor
Structure: begin with a regular case, then add a few asymmetries
```

Give each of the five colors a job:

```text
1. background
2. dark outline
3. main case color
4. shadow or control-panel color
5. accent for a pointer, knob, or highlight
```

#### Step 1: Begin With the Silhouette

Use a single color to establish the body, handle, or antenna. Leave out the knobs, tuning marks, speaker holes, and decoration. At its normal display size, the silhouette should already read as a radio.

```text
Ask first:

If every internal component disappears,
does the outline still look like a radio?
```

#### Step 2: Design the Stair-Step Rhythm

Zoom in on the rounded case, tuning window, and knobs. Before adding pixels, check whether the steps grow or shrink with a deliberate rhythm.

```text
1, 1, 2, 2, 3 pixels
          ↓
a corner turning gradually

1, 4, 1, 3, 1 pixels
          ↓
an accidental-looking bump
```

These numbers are not a formula. They are a way to observe. A rounded case, a circular knob, and the edge of a speaker may each need a different rhythm.

#### Step 3: Assign the Limited Palette

Do not distribute all five colors evenly. Give each one a clear responsibility, then decide where a few highlights should appear.

```text
dark outline defines the object
              ↓
main color establishes the largest mass
              ↓
shadow or panel color divides the structure
              ↓
accent lights the pointer, knobs, or highlights
```

Try suggesting a tuning mark, a speaker hole, or a metal reflection with only one or two pixels. Each time you add a detail, ask:

> If I remove this pixel, does the radio lose important information?

#### Step 4: Break Perfect Symmetry

A regular rectangle is a useful starting point, but perfect symmetry can make the object feel like a generic interface icon. Change only three to five pixels after the main structure is working. For example:

- angle the antenna to one side;
- move the tuning pointer away from the center;
- make one knob slightly larger than the other;
- place two or three highlight pixels on only one side of the case.

Small differences can make the radio feel like a used, physical object while preserving its overall balance.

#### Step 5: Export Two Versions

```text
Source:   32 × 32 px
Display:  320 × 320 px
Scaling:  nearest-neighbor at an integer multiple
```

Place the two versions side by side and ask:

- Is the object recognizable at its original size?
- Does every pixel choice still make sense when enlarged?
- Which components only appear under magnification but become noise at normal size?
- If the canvas shrank to `16 × 16 px`, what would you protect first?

This project trains more than pixel-art technique. It develops a broader creative instinct:

> When space, color, and information are severely limited, what can the image not afford to lose?

---

## 🧪 Try It: Two Lives of the Same Leaf

In Illustrator, Figma, Affinity Designer, or Inkscape, draw a simple leaf with a solid fill. Then:

1. keep the original vector shape;
2. export another copy as a PNG at roughly `64 × 64 px`;
3. enlarge both versions to `800%`;
4. compare their edges, then try changing the curve at the tip of the leaf.

Watch for two differences:

- When the image grows, which version generates a new edge, and which merely enlarges existing pixels?
- When the leaf tip changes, which version edits the rule, and which edits the result?

The vector version still becomes pixels when it appears on your screen. The difference is that those pixels have just been calculated for the size you are viewing.

---

## 🎨 A Note for Artists

- **A few well-placed anchors usually produce a smoother curve.** More nodes do not automatically mean more accuracy. Unnecessary anchors make a contour harder to control.
- **Handles describe direction.** The two handles around a smooth anchor commonly stay aligned; a corner needs a change or break in direction.
- **Separate structure from surface.** Logos, package dielines, sticker outlines, and type benefit from vector geometry. Watercolor grain, scanned paper, and natural light usually belong in raster form.
- **Hybrid workflows are often the most expressive.** Keep contours and type editable as vectors, then bring material texture back with raster marks.
- **Export size still matters.** The vector source can be evaluated again, but a PNG, JPEG, screen, or printed page still needs an appropriate output resolution.

Traditional media make similar choices. A paper-cut template, screen-print stencil, or cutting die depends on a clean, repeatable boundary. A watercolor wash or pencil texture depends on the particular richness of a surface. Digital tools turn that familiar distinction into another editable language.

---

## ⚠ Common Misconceptions

- **Misconception: Every Bézier curve has four points.** Four control points define the common cubic Bézier curve. Other degrees use different numbers of points.
- **Misconception: The curve passes through every control point.** A cubic curve normally passes through `P0` and `P3`; `P1` and `P2` influence its direction and shape.
- **Misconception: More anchor points make a contour more accurate.** Too many anchors often create unwanted ripples and make editing harder.
- **Misconception: Anti-aliasing turns raster artwork into vector artwork.** Anti-aliasing can soften the visible steps with intermediate colors, but it does not replace a fixed pixel result with a geometric rule.
- **Misconception: Vector is always better than raster.** Vector excels at scalable structure; raster excels at complex surfaces. Many artworks need both, and raster artists can turn the visible grid itself into the language of pixel art.

---

## 📦 Engineering Note: What Lives Inside an SVG Path?

SVG can describe a cubic Bézier segment with a small amount of path data:

```text
M 0 80
C 30 0, 70 0, 100 80
```

Here is what it means:

```text
M 0 80          move to the start point P0
C               begin a cubic Bézier segment
30 0            control point P1
70 0            control point P2
100 80          end point P3
```

When a browser displays this path, it evaluates the curve under the current size and rendering conditions, then paints the result into screen pixels. The vector file holds a path that can be evaluated again. The renderer turns that description into something visible here and now.

---

## 🦋 Morpho Observation

In my mind, vector and raster often appear as pairs of corresponding images:

```text
              Vector                         Raster

              🌱 seed                         🌳 grown tree
              🧬 genes                        📷 snapshot
              🎼 score                        🎵 recording
              📜 recipe                       🍞 loaf of bread

         stores how to generate          stores a generated state
```

Seeds, genes, scores, and recipes are all closer to sets of conditions from which something can be produced again. A grown tree, snapshot, recording, or loaf preserves a particular state that has already come into being. Vector resembles the seed side of the comparison: it keeps relationships that can generate a shape again.

Of these comparisons, score and recording give us an especially useful way to examine the difference:

```text
Vector                           Raster

🎼 a score that can be played    🎵 one particular recording
📐 relationships that form       📷 an image already made
   a shape
```

A score preserves relationships among notes and can be performed by another instrument or at another tempo. A recording preserves one performance, including breath, room, and accident. Neither is superior. They keep different things.

```text
Edit the score
        ↓
change what the next performance will produce

Edit the recording
        ↓
alter sound that already exists
```

The analogy is not absolute. Vector artwork is not a complete creative score, and a raster image is not merely a passive snapshot: raster images remain editable, and vector files can contain effects tied to a particular appearance. The comparison isolates one useful distinction. Sometimes we preserve a generated state; sometimes we preserve relationships capable of generating another result.

---

## 🌱 What We Actually Learned

```text
Raster
Stores samples on a fixed grid.

Vector
Stores geometry that can be evaluated again.

Bézier
Uses a small set of control points to define how a curve is generated.
```

Pixels let a finite machine record complicated surfaces. Bézier curves let finite data describe boundaries without binding them to one fixed pixel grid. One preserves a particular set of samples; the other preserves a rule that can be evaluated again.

The next chapter introduces another problem. When two shapes overlap—or a layer of paint only partly hides what lies beneath—how can a computer represent something that is visible, but not completely visible?

> Besides color, does a pixel need to know how “transparent” it is?

---

## References

- [Pierre Bézier, “How Renault Uses Numerical Control for Car Body Design and Tooling,” SAE Technical Paper 680010, 1968](https://saemobilus.sae.org/papers/renault-uses-numerical-control-car-body-design-tooling-680010)
- [“A tour d'horizon of de Casteljau's work,” *Computer Aided Geometric Design*, 2024](https://www.sciencedirect.com/science/article/pii/S0167839624001006)
- [W3C SVG 2 — Paths](https://www.w3.org/TR/SVG/paths.html)
- [Adobe — Raster vs. vector: What are the differences?](https://www.adobe.com/creativecloud/file-types/image/comparison/raster-vs-vector.html)
