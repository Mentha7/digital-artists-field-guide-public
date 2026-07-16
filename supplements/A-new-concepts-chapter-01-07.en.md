# Supplement A: New Concepts

The main chapters follow a fairly direct trail: we encounter a problem, then see how people invented a tool to deal with it. Some ideas, however, branch away from that trail. You can pass them by and still follow the story. Take the detour, and suddenly a dozen familiar features begin to connect.

This supplement collects those detours. We will spend a little more time with each one—why it exists, how to picture it, where the math helps, and what any of it has to do with drawing, painting, editing, and making images on a computer.

You do not need to read the whole supplement at once. Come back whenever a concept appears in the main text. Formulas are simply another way to look at a relationship; if one does not help yet, start with the diagram and the example, then return to the math when you need it.

---

## Chapter 1 · Before Pixel: How Does Continuous Change Become Data?

### 🌱 Sampling

#### Why do we need it?

Light can vary continuously across space, but a computer does not have infinitely many places to store what it sees. It has to decide: **Where will I look? How far apart will my observations be?** Turning continuous variation into a set of discrete measurements is called sampling.

Imagine laying graph paper over a smooth color gradient and checking the color only at the center of each cell:

```text
Continuous light:  BLUE--------VIOLET--------ORANGE
                     |      |      |      |
Sample points:       o      o      o      o
                     |      |      |      |
Recorded colors:     B      B/V    V      O

B = blue   B/V = blue-violet   V = violet   O = orange
```

Sampling answers *where to measure*. Once a measurement has been taken, it still has to be mapped to a finite set of stored values—for example, integers from 0 to 255. That second step is **quantization**. The two often happen one after the other, but they are not the same: sampling divides position; quantization divides value.

#### A simplified model

Let `I(x, y)` be a continuous image, with horizontal and vertical sample spacing `Δx` and `Δy`. A value in the resulting pixel grid can be written as:

```text
P[i, j] = I(iΔx, jΔy)
```

This is the simplest possible model: take a value at one mathematical point. Real camera sensors, scanners, and resampling filters usually gather light or color across a small area instead. Even so, the model reveals something important. Pixel is not a square that was already hiding in the world. It is a record made at a chosen scale of observation.

#### Where does it connect?

- **In this chapter:** Pixel is a storable unit produced by sampling in two dimensions.
- **Later:** resizing, scanning, camera sensors, texture mapping, and brush engines all make decisions about where to sample and how to combine nearby information.

#### 🎨 Why should an illustrator care?

When a fine line vanishes after reduction, a texture turns dirty on export, or a pattern looks fine on screen but breaks in print, the drawing may not be the problem. The sampling scale may have changed. Understanding sampling helps you make deliberate choices about canvas size, resampling, texture density, and final output.

---

### 🌱 Aliasing

#### Why do we need the term?

With too few samples, a computer can do more than miss detail: it can record a pattern that was never there. That false pattern is aliasing.

Here, sparse observations turn fine alternating stripes into broad bands:

```text
Original stripes:  █ █ █ █ █ █ █ █ █ █ █ █
                   ^   ^  ^   ^    ^
Sample values:     B   B  W   W    B
                   |   |  |   |    |
Perceived pattern: ██████         ███
```

`B` means the sample landed on black; `W` means it landed on white. The recorded result looks like a much slower, wider pattern, even though no such bands exist in the original.

This is what makes aliasing so troublesome: after sampling, different originals may produce the same data. The computer can no longer tell which one was really there. In still images, aliasing appears as stair-stepped edges, moiré, or broken fine lines. In motion, it can become shimmer, crawling edges, or a wheel that seems to spin backward.

#### What is anti-aliasing doing?

Anti-aliasing is not simply smearing a jagged edge. It tries to estimate how much of a pixel is covered by a shape, or how much color reaches that pixel, so a limited grid can represent a partial crossing:

```text
Black or white only       Estimated coverage

....██..                  ..░▒██..
..██....                  .░██▒...
██......                  ▒██░....
```

The gray pixels are not dirty fringe. They encode the fact that the line passes through only part of a pixel.

> **Common misconception:** anti-aliasing can reduce artifacts created by sampling, but it cannot recover detail that was never captured. Very fine textures still need appropriate filtering—or redesign—before they are reduced.

#### Where does it connect?

- **In this chapter:** it explains why “more pixels” is not the whole story. Sample density must also match the scale of detail in the image.
- **Later:** vector rasterization, selection edges, type rendering, image resizing, and animation all face aliasing.

#### 🎨 Why should an illustrator care?

Pixel art may deliberately preserve hard steps as part of its visual language. Accidental jaggies and moiré in an otherwise smooth illustration are something else. Understanding aliasing helps you tell a chosen pixel edge from an artifact introduced by the output pipeline.

---

## Chapter 2 · Before Bézier: Who Is Actually Controlling the Curve?

### 🌱 Anchor Point

#### Why do we need it?

If every curve had to be stored as thousands of tiny points, editing it would be painfully clumsy. A Bézier curve takes a different approach: store a small number of meaningful points and their relationships, then generate the curve from them.

An anchor point normally lies on the path. It marks where a segment begins or ends, or where two segments meet:

```text
            path
        .----------.
      O              O
   anchor          anchor
```

Move an anchor and the position and extent of the path change directly. Delete one and the neighboring segments may be reconnected. An anchor is not a decoration attached to a curve; it is a node in the path's structure.

#### Where does it connect?

- **In this chapter:** anchor points are part of the finite description used to produce a scalable curve.
- **Later:** Pen tools, vector masks, type outlines, clipping paths, and shape animation all use anchors.

#### 🎨 Why should an illustrator care?

More anchors do not automatically make a path more accurate. Too many often create lumpy contours that are hard to revise; too few may fail to describe an important turn. Clean paths tend to place anchors where the structure actually changes—at extrema, clear corners, or meaningful changes in curvature—not at evenly spaced intervals around the outline.

---

### 🌱 Control Point

#### Why do we need it?

Two anchors tell us where a curve starts and ends, but not how it should bend along the way. Control points provide direction and pull.

```text
control o--------O anchor
                  \
                   \  direction leaving the anchor
                    '------O anchor--------o control
```

In many drawing applications, the lines extending from an anchor are called direction handles; the ends of those handles correspond to control points. A control point usually does not lie on the finished curve. Think of it as a magnet that changes the direction in which the path leaves or approaches an anchor, and how strongly it bends.

A longer handle usually extends its influence farther. Rotating the handle changes the tangent direction. At a smooth point, the two handles often remain collinear so the path flows through the anchor. At a corner point, each side can be adjusted independently.

> **Common misconception:** a control point is not a waypoint the curve must pass through. Moving it changes the rule that generates the curve.

#### Where does it connect?

- **In this chapter:** control points explain how a handful of stored values can produce a wide range of curves.
- **Later:** type design, motion paths, vector masks, and parametric animation use the same idea of indirect control.

#### 🎨 Why should an illustrator care?

When a contour bulges or a join develops a kink, the anchor may be in the right place while the handles are not. Learning to read direction and handle length shifts the task from “add more points until it behaves” to “adjust the force shaping this segment.” The result is usually cleaner and easier to edit.

---

### 🌱 De Casteljau's Algorithm

#### Why do we need it?

A Bézier curve may feel like a flexible strip being pulled by its handles, but a computer cannot draw by feel. It needs a stable way to calculate positions on the curve. De Casteljau's algorithm uses one wonderfully plain operation: **linear interpolation, repeated between pairs of points.**

For a cubic Bézier with points `P0`, `P1`, `P2`, and `P3`, begin by taking the same fraction `t` along each neighboring line:

```text
Level 0:  P0----------P1----------P2----------P3
             \ A0        \ A1        \ A2

Level 1:      A0----------A1----------A2
                 \ B0        \ B1

Level 2:          B0----------B1
                      \ C

Level 3:              C
```

`C` is the point on the curve at parameter `t`. As `t` moves from 0 to 1, `C` traces the entire curve.

#### The algorithm in equations

Linear interpolation is:

```text
L(A, B, t) = (1 - t)A + tB
```

Apply it repeatedly:

```text
A0 = L(P0, P1, t)   A1 = L(P1, P2, t)   A2 = L(P2, P3, t)
B0 = L(A0, A1, t)   B1 = L(A1, A2, t)
C  = L(B0, B1, t)
```

At `t = 0`, the result is `P0`; at `t = 1`, it is `P3`. Every intermediate step is only “move the same fraction along a line.” A complex curve grows from a sequence of simple moves.

The algorithm can also split a Bézier exactly at any value of `t`, which makes it useful for local editing, rasterization, and adaptive subdivision.

#### Where does it connect?

- **In this chapter:** it gives one concrete answer to the question, “How can finite control points produce a continuous curve?”
- **Later:** vector-to-pixel conversion, font rendering, and motion paths all require positions along curves to be evaluated repeatedly.

#### 🎨 Why should an illustrator care?

You never need to calculate De Casteljau's algorithm by hand. It is still useful because it corrects a common intuition: the application is not joining control points with a mysterious smooth line. It is continuously interpolating between them. Anchors, handles, subdivision, and animation parameters are all expressions of the same underlying idea.

---

## Chapter 3 · Beyond Alpha: How Many Tables Can One Image Contain?

### 🌱 Channel

#### Why do we need it?

A pixel does not have to store a single answer. A color image usually records red, green, and blue components; an image with transparency adds Alpha. Pull the same component from every pixel in the image, and you have a channel.

```text
AN RGBA IMAGE

Each pixel stores four values:

Pixel (x, y) = (R, G, B, A)
                 |  |  |  |
                 |  |  |  +-- Alpha: opacity
                 |  |  +----- Blue component
                 |  +-------- Green component
                 +----------- Red component


Extract the same component from every pixel:

+----------+  +----------+  +----------+  +----------+
| R R R R  |  | G G G G  |  | B B B B  |  | A A A A  |
| R R R R  |  | G G G G  |  | B B B B  |  | A A A A  |
| R R R R  |  | G G G G  |  | B B B B  |  | A A A A  |
+----------+  +----------+  +----------+  +----------+
 R channel     G channel     B channel     A channel
```

A channel is a table of values covering the entire canvas. Applications often display a single channel as grayscale so that we can read it: lighter areas hold higher values, darker areas lower ones. That is a visualization. It does not necessarily mean the file literally contains four separate grayscale pictures.

#### How is a channel different from a layer?

Layers are more like sheets of imagery that can be moved, edited, and composited independently. Channels separate one dimension of data from the same collection of pixels:

```text
Layers:    leaves above / background below / text
Channels:  red values / green values / blue values / alpha values
```

Both separate information, but according to different rules. Applications can also use channels to store selections, masks, spot colors, depth, and other data.

#### Where does it connect?

- **In this chapter:** Alpha is not a transparency label attached to the outside of an image. It is a value that can change at every pixel: an Alpha channel.
- **Later:** masks, selections, color correction, spot-color printing, and 3D depth all rely on the idea of one image carrying several fields of values.

#### 🎨 Why should an illustrator care?

When you need to isolate the blue in a sky, inspect a cutout edge, save a complex selection, or use a black-and-white texture as transparency, the channel view can be more revealing than the full-color composite. It makes hidden data temporarily visible.

---

### 🌱 Premultiplied Alpha

#### Why do we need it?

Suppose a red pixel is only 25% opaque. We can store what color it is separately from how opaque it is:

```text
Straight alpha
Color C = (1, 0, 0)
Alpha A = 0.25
```

Or we can multiply the color by Alpha in advance and store how much red the pixel can actually contribute to the result:

```text
Premultiplied alpha
C' = A x C = (0.25, 0, 0)
A  = 0.25
```

With straight alpha, RGB and Alpha are relatively independent. With premultiplied alpha, RGB already includes the effect of opacity. At complete transparency, premultiplication has one natural value: `RGB = 0, A = 0`.

#### Why do rendering systems use it?

When an image is scaled, rotated, blurred, or composited, software interpolates between neighboring pixels. A transparent pixel stored with arbitrary RGB may hide a color that leaks into the edge during interpolation, producing a dark, light, or colored fringe. Premultiplication ties color contribution to coverage, which makes many filtering and compositing operations behave more naturally:

```text
Straight:       hidden white RGB + zero A --filter--> white fringe
Premultiplied:  color fades together with A --------> stable edge
```

Premultiplication is not a magic “remove fringe” switch. If one stage treats premultiplied data as straight—or straight data as premultiplied—the mismatch can create halos of its own. The entire pipeline has to know which representation it is handling.

#### Why does the compositing equation get shorter?

For a straight-alpha source color `Cs` over an opaque backdrop `Cb`:

```text
C_out = As x Cs + (1 - As) x Cb
```

If the source is already stored as `cs = As x Cs`:

```text
c_out = cs + (1 - As) x cb
```

The important change is not merely one fewer multiplication. The data now directly describes how much color a pixel contributes. PNG normally stores straight alpha, while many real-time rendering systems use premultiplied alpha internally. Storage format and working representation do not have to be the same.

#### Where does it connect?

- **In this chapter:** it carries Alpha from “an opacity value” to “a way opacity and color are stored together.”
- **Later:** layer compositing, filters, scaling, glow effects, and video rendering all encounter conversions between straight and premultiplied alpha.

#### 🎨 Why should an illustrator care?

When a transparent texture develops a fringe that does not belong to the image, do not assume the only solution is to erase the edge again. Export settings, matte colors, Alpha interpretation, and the compositing pipeline may be closer to the source of the problem.

---

## Chapter 4 · Beyond Layers: How Do Many Images Become One?

### 🌱 Compositing

#### Why do we need it?

Separating an image into layers does not yet produce the final picture. At every pixel, the application must answer: How much of the source covers this spot? How much of the backdrop remains visible? How do their colors contribute to what appears on screen? **Compositing** is the process that calculates a single result from multiple image elements.

```text
THREE INPUTS TO A COMPOSITE

+------------------+
| SOURCE           |
|                  |
|      LEAVES      |
|                  |
+------------------+

+------------------+
| ALPHA / MASK     |
|                  |
| black = hidden   |
| gray  = partial  |
| white = visible  |
+------------------+

+------------------+
| BACKDROP         |
|                  |
|       SKY        |
|                  |
+------------------+

         |
         v
     COMPOSITE
         |
         v

+------------------+
|                  |
|  LEAVES IN SKY   |
|                  |
+------------------+
```

The most common rule is **source-over**: place the source over the backdrop. With an opaque backdrop, the basic relationship is:

```text
result = source x source alpha
       + backdrop x (1 - source alpha)
```

At a single pixel, `Alpha = 0.75` means:

```text
Source contribution:    █████████░░░  75%
Backdrop contribution:  ███░░░░░░░░░  25%
                              |
                              v
Result: 75% source color + 25% backdrop color
```

When source and backdrop can both be transparent, define the uncovered portion first:

```text
Uncovered portion = 1 - source opacity
```

Then the relationship is easier to read in words:

```text
Output opacity
  = source opacity
  + backdrop opacity x uncovered portion

Output color contribution
  = source color contribution
  + backdrop color contribution x uncovered portion
```

In compact premultiplied-alpha notation, the same relationship is:

```text
a_out = a_s + a_b(1 - a_s)
c_out = c_s + c_b(1 - a_s)
```

Here, `s` means source and `b` means backdrop. The equations are not averaging two colors. They describe how much space the source occupies and how much of the backdrop can still show through.

#### Compositing is not the same as blending

Compositing primarily decides **which images contribute where and by how much**. A blend mode changes **how their color values interact once they do**:

```text
Coverage:  What is on top? How much shows?  --> Compositing
Color:     How do lightness and hue interact? --> Blend mode
```

Rendering systems combine these stages, so Alpha, layer order, and masks still matter when you change a blend mode.

#### Where does it connect?

- **In this chapter:** layers preserve independent content; compositing temporarily turns that content into the visible image.
- **Later:** blend modes, masks, adjustment layers, video effects, and 3D rendering all use compositing rules.

#### 🎨 Why should an illustrator care?

Once you understand compositing, it becomes easier to tell whether an effect calls for lower opacity, a different mask, a new layer order, or another blend mode. All four change the apparent stack, but they intervene at different points in the process.

---

### 🌱 GPU (Graphics Processing Unit)

#### Why do we need it?

A 4000 × 4000 canvas contains sixteen million pixels. A single blur may ask every pixel to inspect many neighbors. While you paint, zoom, or preview a layer effect, those calculations have to be repeated quickly enough to feel immediate.

A CPU is excellent at complex tasks with varied control flow, and it can also work in parallel. A GPU has a large number of execution units designed to apply similar operations across many pixels, vertices, or fragments:

```text
Task: apply the same color transform to many pixels

Pixels:   ■ ■ ■ ■ ■ ■ ■ ■ ■ ■ ■ ■
          | | | | | | | | | | | |
Threads:  . . . . . . . . . . . .

          Similar work is distributed across many threads.
```

This does not mean a GPU calculates every pixel at once. Threads are grouped, scheduled, and executed in batches. Memory bandwidth, branching, canvas size, filter radius, and hardware limits still matter. The useful idea is that many graphics tasks contain highly repetitive data-parallel work, and GPUs are built to handle that structure efficiently.

#### Why can an effect still lag?

Parallelism is not free. Performance can fall when every pixel must inspect a huge neighborhood, nearby threads follow very different branches, or data has to travel repeatedly between CPU and GPU. An application may also keep some operations on the CPU for compatibility, precision, or algorithmic reasons.

```text
larger canvas
  + wider filter neighborhood
  + more layers
  + higher precision
  = more computation and more memory traffic
```

#### Where does it connect?

- **In this chapter:** smooth live layer previews are often possible because much of the display and compositing work can be sent to the GPU.
- **Later:** blend modes, brush engines, warping, 3D, video, and machine-learning-assisted tools all use GPU parallelism.

#### 🎨 Why should an illustrator care?

Knowing what a GPU is good at helps make sense of messages such as “hardware acceleration disabled,” “out of video memory,” or “reduced-quality preview.” When a document slows down, you can ask whether to reduce the preview, shrink a filter radius, merge temporary layers, or inspect GPU memory and drivers—instead of treating every slowdown as proof that the entire computer is too old.

---

## Chapter 5 · Before Blend Modes: In What Space Do Digital Colors Meet?

### 🌱 Linear Color

#### Why do we need it?

If the number 0.5 means half as much light, adding two values of 0.5 should give approximately 1.0. But the values in many everyday image files are not proportional to physical light. They have been encoded nonlinearly to use limited numeric precision more effectively and to suit the behavior of displays and human vision.

In a **linear color representation**, values are proportional to relative light intensity:

```text
Linear value:  0.00 ---- 0.25 ---- 0.50 ---- 0.75 ---- 1.00
Light amount:    0%       25%       50%       75%      100%
```

Adding light, calculating coverage, and performing many blur and resampling operations behave more like physical light in this space.

#### Is linear sRGB a different set of colors?

No. Linear sRGB and ordinary sRGB use the same red, green, and blue primaries and the same white point, so their gamut boundaries are the same. What changes is how the numbers encode lightness. Standard sRGB uses a nonlinear transfer function; linear sRGB uses values proportional to light.

```text
THE SAME COLOR
   |
   +-- sRGB-encoded value: good for display, storage, and exchange
   |
   +-- linear-sRGB value:  useful for many light calculations
```

“Linear” describes the transfer function. It does not mean “wider gamut,” nor does it automatically imply greater bit depth.

#### Where does it connect?

- **In this chapter:** blend and compositing results depend on whether their calculations happen in linear light or in a nonlinear encoded space.
- **Later:** resizing, blur, color management, HDR, 3D lighting, and rendering all distinguish display encoding from linear light.

#### 🎨 Why should an illustrator care?

When the midpoint between two colors looks too dark, a glow turns muddy, or a gradient behaves differently than expected, the chosen colors may not be the problem. The interpolation or composite may be happening in a different space. Linear color helps you recognize when an operation should respect light—and when an application is deliberately preserving a traditional or stylistic result instead.

---

### 🌱 Gamma Space

#### Why do we need it?

Human vision is particularly sensitive to changes in dark tones. Add a little light in darkness and the change is easy to notice; add the same physical amount to an already bright area and it feels less dramatic. If we distributed a limited set of code values evenly across physical light intensity, many values would be spent in highlights we do not distinguish as easily, while shadows could develop visible steps.

Nonlinear encoding places more of those values where vision is sensitive. People often use **gamma space** as informal shorthand for a working space whose values have been encoded with a gamma-like curve:

```text
50% of maximum linear light
              |
              |  encode as sRGB
              v
     stored value: 0.735
```

Gamma space is not one specific color space parallel to RGB or Lab. It is a loose description of the relationship between stored values and light.

#### Are gamma 2.2 and sRGB the same thing?

No. A simple power function is often used to build intuition:

```text
encode: V_encoded ~= V_linear^(1/gamma)
decode: V_linear  ~= V_encoded^gamma
```

`gamma` is often approximated as 2.2. The actual sRGB standard uses a piecewise transfer function: it is linear close to black, then follows a curve whose exponent is about 2.4. Calling sRGB “gamma 2.2” is common shorthand, not the exact equation.

One useful example: an sRGB encoded value of `0.5` decodes to about `0.214` in linear light, not half the light.

```text
sRGB numeric midpoint:  0.500
                          |
                          v  decode
Linear-light value:     0.214
```

That is why averaging encoded sRGB numbers directly often produces a midpoint darker than a physical-light average.

#### Should every operation happen in linear light?

Operations intended to model amounts of light—physical light addition, many composites, resampling, and blur—are often more meaningful in linear light. But art software is also shaped by history, artistic expectation, and established blend-mode definitions. Some modes intentionally operate on encoded values because that produces the familiar result artists expect.

The better question is not “Is gamma space wrong?” It is:

> Is this operation trying to model light, or manipulate color values encoded for display and creative use?

#### Where does it connect?

- **In this chapter:** gamma encoding changes what the numbers entering a blend formula mean, which can alter gradients and midtones.
- **Later:** ICC color management, display calibration, HDR, cross-application exchange, and web output all require us to distinguish color space, transfer function, and display behavior.

#### 🎨 Why should an illustrator care?

You do not need to memorize the piecewise sRGB equation to paint. You do need to know that “half the number” does not necessarily mean “half the light.” When two applications, document settings, or rendering engines produce different blends, their gamma and linear-light behavior belongs near the top of the checklist.

---

### 🌱 Porter–Duff Operators

#### Why do we need them?

“Put A over B” is only one possible coverage relationship. We may want to keep only their overlap, show the source only where no backdrop exists, or use the source shape to cut a hole in the backdrop. In 1984, Thomas Porter and Tom Duff organized these possibilities into a systematic set of operators.

They begin by naming the two images:

```text
S = source      the image being introduced
B = backdrop    the image already present
```

The operator then decides which coverage regions contribute to the result:

```text
          S only   overlap   B only
             |        |        |
          ░░░░░░░░██████████▒▒▒▒▒▒▒▒

Source Over:       keep S; keep the part of B not covered by S
Source In:         keep only the part of S that overlaps B
Source Out:        keep only the part of S outside B
Destination Out:   use S to cut a hole in B
```

The classic system contains twelve operators. Source-over, using premultiplied alpha, is:

```text
a_out = a_s + a_b(1 - a_s)
c_out = c_s + c_b(1 - a_s)
```

Porter–Duff operators describe how much coverage and color the source and backdrop contribute. Artistic blend modes such as Multiply, Screen, and Overlay define another part of the process: how their color components interact. The two can be combined, but they are not interchangeable.

#### Where does it connect?

- **In this chapter:** it gives us a richer grammar for the ways layers can meet than ordinary top-to-bottom stacking.
- **Later:** masks, clipping, cutouts, erasing, node-based compositing, and web graphics APIs all contain echoes of these operators.

#### 🎨 Why should an illustrator care?

Clipping masks, “show inside,” subtract-from-selection, and intersection commands can look like unrelated buttons. Underneath, they ask variations of the same coverage question. Once you see the Porter–Duff logic, these commands become a set of spatial relationships you can combine rather than a list of menu items to memorize.

---

## Chapter 6 · After Rasterization: Where Do Unknown Pixels Come From?

### 🌱 Interpolation

#### Why do we need it?

When an image is enlarged, rotated, or warped, positions on the new grid rarely land exactly on the centers of old pixels. The application has to estimate what color belongs at a new position from values it already knows. Interpolation is the family of methods used to estimate values between known samples.

```text
Known pixel centers:  A O----------------O B
                            x new position

Question: should x be more like A or more like B?
```

The simplest linear interpolation is:

```text
C(t) = (1 - t)A + tB,   0 <= t <= 1
```

At `t = 0.25`, the new point is closer to A, so it contains 75% of A and 25% of B.

#### How do common methods differ?

```text
Nearest neighbor   copy the nearest pixel
Bilinear           combine a 2 x 2 neighborhood
Bicubic            use a larger neighborhood for a smoother estimate
```

Nearest neighbor preserves crisp pixel blocks and works well for pixel art and some masks. Bilinear is fast and smooth. Bicubic often looks smoother still, but it can introduce slight sharpening, halos, or overshoot. A longer algorithm name is not a guarantee of a better result; the right choice depends on the image and the intention.

Interpolation also depends on color space. Averaging gamma-encoded values directly produces a different result from converting them to linear light, averaging there, and encoding them again.

> **Common misconception:** interpolation can invent a plausible value, but it cannot prove that the original detail was ever there. Enlarging a small image does not automatically restore information that has been lost.

#### Where does it connect?

- **In this chapter:** vector rasterization and bitmap transforms both have to map continuous positions onto a pixel grid.
- **Later:** canvas scaling, brush textures, image warping, animation in-betweening, 3D textures, and super-resolution all revisit the question, “How should we estimate an unknown value?”

#### 🎨 Why should an illustrator care?

Interpolation changes line edges, pixel art, transparent textures, and fine patterns. Inspecting an export at 100% and choosing a resampling method for the actual character of the work is usually more reliable than selecting whichever option has the most impressive name.

---

## Chapter 7 · Beyond Selection: An Edge Does Not Have to Be Black or White

### 🌱 Feather

#### Why do we need it?

The simplest selection has two states: selected or not selected. Real edges, however, are shaped by depth of field, translucent material, hair, and soft shadow. They rarely behave like paper cut with scissors.

Feathering turns an abrupt boundary into a gradual change in selection strength:

```text
FROM UNSELECTED TO FULLY SELECTED

HARD SELECTION

Position:    1     2     3     4  |  5     6     7     8
Strength:    0%    0%    0%    0% | 100%  100%  100%  100%
Display:     .     .     .     .  |  █     █     █     █
                                  ^
                                  abrupt boundary


FEATHERED SELECTION

Position:    1     2     3     4     5     6     7     8
Strength:    0%    0%   10%   30%   60%   90%  100%  100%
Display:     .     .     ░     ▒     ▓     █     █     █
                        |<--- gradual boundary --->|

.  unselected
░  lightly selected
▒  partly selected
▓  mostly selected
█  fully selected
```

Feathering does not turn “selected” into “unselected.” It inserts a transition between the two. A fill, color adjustment, or deletion passing through that region gradually changes from having no effect to taking full effect.

If selection strength is `S`, an edit can be simplified as:

```text
result = S x edited image + (1 - S) x original image
```

Where `S = 1`, the edit applies completely. Where `S = 0`, the original remains unchanged. Intermediate values receive only part of the edit. Feathering changes the selection or mask itself; it does not first blur the image edge, although the eventual edit will have a soft transition.

#### What does the radius mean?

Feather radius roughly controls the width of the transition, but the exact calculation can vary by application, edge shape, and resolution. The same 10 pixels mean something very different in a 200-pixel icon and an 8000-pixel painting.

#### Where does it connect?

- **In this chapter:** feathering turns a Boolean selection into a continuous weight.
- **Later:** masks, local color adjustments, depth composites, shadows, and cutout edges all need soft selections.

#### 🎨 Why should an illustrator care?

Too little feathering makes an adjustment look pasted on. Too much lets the effect spill past the real edge. Rather than memorizing a universal pixel value, judge the transition width against the canvas size, the nature of the subject's edge, and the intended viewing distance.

---

### 🌱 Quick Mask

#### Why do we need it?

“Marching ants” show the rough boundary of a selection, but they do not clearly reveal whether a pixel is selected by 20%, 50%, or 90%. Quick Mask temporarily turns the selection into a visible, paintable grayscale mask and adds a colored overlay to help us inspect it.

```text
SELECTION DATA     GRAYSCALE MASK     ON-CANVAS OVERLAY

100% selected  --> white          --> usually no overlay
 50% selected  --> gray           --> translucent overlay
  0% selected  --> black          --> red film overlay
```

This is the relationship in Photoshop's default “Masked Areas” mode. The display can be reversed in the options, so the reliable thing to read is the mask value—not a memorized rule that red must always mean one state.

In Quick Mask mode, brushes, gradients, blur, and filters can edit the selection directly. When you leave the mode, the grayscale values become different strengths of selection again.

#### Why is it “quick”?

Quick Mask is not a lower-quality selection or another file format. It simply brings hidden selection data into the painting interface. Instead of repeatedly opening a numeric panel, you can revise the selection as if you were painting a black-and-white image.

#### Where does it connect?

- **In this chapter:** it reveals that a selection can be a continuous field of values, not merely a dotted outline.
- **Later:** layer masks, channels, local adjustments, and node-based masks use similar representations.

#### 🎨 Why should an illustrator care?

Hair, smoke, sheer fabric, and watercolor edges are difficult to capture with one pass of a lasso. Quick Mask turns selection into a drawing process: establish the broad region with a large brush, then refine its rhythm with smaller brushes, gradients, and erasing.

---

### 🌱 Morphology

#### Why do we need it?

Sometimes a selection has the right general shape but needs to grow outward, contract inward, or lose a few isolated specks. Pixel-by-pixel cleanup is slow, while blur softens an edge that may need to remain crisp. Mathematical morphology offers another family of tools: change a region according to the shape of its neighborhood.

The two basic operations are dilation and erosion:

```text
DILATION: GROW OUTWARD

Before          After
..██..          .████.
.████.    -->   ██████
..██..          .████.


EROSION: CONTRACT INWARD

Before          After
.████.          ..██..
██████    -->   .████.
.████.          ..██..
```

An algorithm moves a small shape across the image. That shape is called a **structuring element**. It may be square, circular, or something else; its size and geometry change the result.

#### More than “fatter” and “thinner”

Combining erosion and dilation in different orders produces other useful operations:

- **Opening:** erode, then dilate. Often removes small protrusions and isolated bright specks.
- **Closing:** dilate, then erode. Often fills small holes and narrow gaps.

Morphology is commonly introduced with binary images, but it can also be extended to grayscale masks. Commands such as Expand, Contract, Minimum, and Maximum do not necessarily use identical parameters or edge rules in every application, yet they share this neighborhood-based idea.

#### Where does it connect?

- **In this chapter:** morphology changes the overall shape of a selection, unlike feathering, which changes the softness of its edge.
- **Later:** cutout cleanup, line-weight changes, binary image processing, computer vision, and procedural textures all use morphological operations.

#### 🎨 Why should an illustrator care?

If a cutout retains a thin rim of background color, slightly contracting the mask and then adding a very small feather can be more stable than tracing the entire edge with a soft eraser. Morphology lets you separate two decisions: where the edge should move, and how soft that edge should be.

---

### 🌱 Color Range

#### Why do we need it?

Lassos and paths select by position, but many subjects do not have clean geometric outlines. We may want every teal leaf, the brightest clouds in a sky, or the warm-gray paper surrounding a scanned drawing. Color Range reframes the problem: **Which pixels are similar enough in color or tone to the sampled color?**

```text
Sample color: TEAL
        |
        v
Compare every region with the sample
        |
        +-- teal leaves
        |     similarity: very high
        |     selection:  █████  mostly selected
        |
        +-- blue shadows
        |     similarity: moderate
        |     selection:  ▒▒▒░░  partly selected
        |
        +-- orange flowers
              similarity: very low
              selection:  .....  not selected
```

“Similar enough” is usually controlled by tolerance or **Fuzziness**. A narrow setting is strict; a wider setting gives neighboring colors different selection strengths. Many implementations produce a grayscale selection rather than a simple selected/not-selected result.

#### Why might the same color not be selected everywhere?

An application may also consider lightness, color model, sampling method, and spatial position. Some tools can localize color clusters around the sample point so a similar color on the far side of the image is less likely to be included by accident.

```text
close in color + close in space  --> likely the same subject
close in color + far apart       --> possibly a coincidence
```

Shadow, reflection, transparency, and compression noise mean that one object usually contains a range of colors, not one exact RGB value. Color Range is therefore most useful as a strong first draft, followed by mask and brush refinement.

#### Where does it connect?

- **In this chapter:** it shows that a selection can begin with pixel properties rather than a geometric boundary.
- **Later:** color spaces, color difference, local correction, keying, and computer vision will ask more precise versions of “How similar are these colors?”

#### 🎨 Why should an illustrator care?

Color Range can quickly build the skeleton of a selection when cleaning scanned line art, replacing a background, shifting the hue of a group of leaves, or extracting highlights from a complex texture. Treat it as an editable starting point, not a promise that one click will identify the subject perfectly.

---

## 🧭 How to Extend This Supplement

New entries do not need to follow an identical form, but readers should be able to find six things:

1. **Why do we need it?** Begin with the problem the older approach could not solve, then give the concept its name.
2. **One genuinely useful diagram.** ASCII should clarify structure, space, process, or numerical relationships—not merely decorate the page.
3. **Only the math or algorithm that helps.** Build the intuition first. Do not add a formula simply to make the entry look technical.
4. **Its connection to the current chapter.** Show where this detour branches from the main trail.
5. **Where it will appear again.** Help readers connect isolated software features into knowledge they can carry between tools.
6. **Why it matters in creative practice.** Return to the canvas, export, print, animation, or another situation the reader can observe and test.

Keep technical facts, simplified teaching models, and imaginative analogies distinct from one another.

---

## 📚 References and Further Reading

- MIT OpenCourseWare, [*Sampling and Aliasing* course materials](https://ocw.mit.edu/courses/6-837-computer-graphics-fall-2012/resources/mit6_837f12_lec17/)
- Stanford Computer Graphics Laboratory, [*Sampling and Antialiasing*](https://graphics.stanford.edu/courses/cs248-01/samp/samp1.html)
- W3C, [*SVG 2 — Paths*](https://www.w3.org/TR/SVG/paths.html)
- Thomas Porter and Tom Duff, [*Compositing Digital Images*](https://keithp.com/~keithp/porterduff/p253-porter.pdf), 1984
- W3C, [*Compositing and Blending Level 1*](https://www.w3.org/TR/compositing-1/)
- W3C, [*CSS Color Module Level 4*](https://www.w3.org/TR/css-color-4/) (sRGB and linear-sRGB transfer functions)
- W3C, [*Portable Network Graphics (PNG) Specification, Third Edition*](https://www.w3.org/TR/png-3/)
- Microsoft Learn, [*Premultiplied Alpha*](https://learn.microsoft.com/en-us/windows/apps/develop/win2d/premultiplied-alpha)
- NVIDIA, [*CUDA Programming Guide*](https://docs.nvidia.com/cuda/cuda-programming-guide/)
- OpenCV, [*Eroding and Dilating*](https://docs.opencv.org/4.x/db/df6/tutorial_erosion_dilatation.html)
- Adobe Photoshop User Guide, [*Select a color range in an image*](https://helpx.adobe.com/photoshop/desktop/make-selections/freehand-selections/select-a-color-range-in-photoshop.html)
- Adobe Photoshop User Guide, [*Create and edit a temporary Quick Mask*](https://helpx.adobe.com/photoshop/using/create-temporary-quick-mask.html)
- Adobe Photoshop User Guide, [*Define a feathered edge for an existing selection*](https://helpx.adobe.com/photoshop/desktop/make-selections/refine-modify-selections/define-feathered-edges.html)
