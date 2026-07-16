# Digital Artist’s Field Guide

[中文](README.md) · **English**

An open field guide for artists who want to understand digital images, creative tools, and the ideas hidden inside them. 🌱

> How can a machine built from finite numbers draw curves, light, transparency, and a world that seems almost infinite?

[Start reading](#-start-reading) · [Concept supplement](#-concept-supplement) · [How the guide works](#-how-the-guide-works) · [Roadmap](#-roadmap) · [Contribute](#-contribute) · [License](#-license)

## 🔍 What Is This?

Digital artists work with Pixel, Vector, Alpha, Layer, Blend Mode, and a small forest of image formats every day. These ideas are buried so deeply in our menus and toolbars that they can feel inevitable—until we stop and ask a few questions:

> Why do some images reveal a grid of little squares when we zoom in?  
> How can a curve stay sharp no matter how large it becomes?  
> Is transparency a color, or another kind of information?  
> Why do we need layers on the canvas and so many formats when we save the finished image?

This is not a feature-by-feature software guide. Instead, we go back to the problems that came before the tools: what people were trying to do, where the old methods failed, and how a different way of thinking became necessary.

Once we understand that story, we remember more than where a button lives. Even when the software changes, we still know what we are working with and why one choice may serve the artwork better than another.

## 📖 Start Reading

| Chapter | The question that starts it | 中文 | English |
| --- | --- | --- | --- |
| Chapter 1 · A Finite Machine Sees an Infinite World · Pixel | How can a finite machine hold a world that seems continuous? | [阅读](chapters/01-why-pixel.md) | [Read](chapters/01-why-pixel.en.md) |
| Chapter 2 · Store the Rule, Not the Result · Bézier / Vector | Can a curve exist without being stored as countless points? | [阅读](chapters/02-why-bezier.md) | [Read](chapters/02-why-bezier.en.md) |

## 🌱 Concept Supplement

The main chapters keep the story moving. Supplement A takes the side paths that deserve more room: why sampling can invent false patterns, how control points shape a curve, how Alpha participates in a composite, and why digital color moves between linear light and gamma-encoded space.

[Read Supplement A in English](supplements/A-new-concepts-chapter-01-07.en.md) · [阅读中文版 Supplement A](supplements/A-new-concepts-chapter-01-07.md)

| Main chapter | Concepts in the supplement |
| --- | --- |
| Chapter 1 · Pixel | Sampling, Aliasing |
| Chapter 2 · Bézier / Vector | Anchor Point, Control Point, De Casteljau's Algorithm |
| Chapter 3 · Alpha | Channel, Premultiplied Alpha |
| Chapter 4 · Layer | Compositing, GPU |
| Chapter 5 · Blend Mode | Linear Color, Gamma Space, Porter–Duff Operators |
| Chapter 6 · Rasterize | Interpolation |
| Chapter 7 · Selection | Feather, Quick Mask, Morphology, Color Range |

## 🌿 How the Guide Works

Every chapter begins with a question worth asking. We look at the old approaches first, including the awkward detours and useful failures, before making our way toward the concepts that now feel familiar.

Some ideas are best told through stories. Others need an equation. Still others make sense as soon as they become an ASCII drawing. We also design small experiments and art projects that bring the idea back into the studio—into images, materials, and the decisions artists actually make. 🎨

Metaphors are welcome here, and curiosity is allowed to wander, but a metaphor should never stand in for a fact. We want to make difficult ideas clear without pretending that every question has a quick or perfectly certain answer.

## 🗺️ Roadmap

`[x]` means that the Chinese and English editions are substantially complete.  
`[ ]` means that the chapter is still waiting to be written or revised.

### 🖥️ Volume I · The Digital Canvas

- [x] 01 A Finite Machine Sees an Infinite World · Pixel
- [x] 02 Store the Rule, Not the Result · Bézier / Vector
- [ ] 03 Alpha and Transparency
- [ ] 04 Layer and Editable Structure
- [ ] 05 Blend Mode and Color Relationships
- [ ] 06 Rasterize: When Rules Become Pixels
- [ ] 07 Selection: Defining a Local Area
- [ ] 08 Clipping Mask, Layer Mask, and Alpha Lock
- [ ] 09 Brush Engine: Why Does a Digital Brushstroke Look Continuous?
- [ ] 10 GPU: Who Does the Math When the Brush Touches Down?

### 🌈 Volume II · Light & Color

- [ ] RGB: Why Do Our Eyes Determine the Screen?
- [ ] CMYK: Why Does Paper Use Subtractive Color?
- [ ] Spot Color and Riso
- [ ] HSL / HSV / Lab
- [ ] Gamut and Out-of-Gamut Color
- [ ] ICC Profile and Color Management
- [ ] HDR and Display Brightness

### 💾 Volume III · Image & Memory

- [ ] PNG
- [ ] JPEG
- [ ] TIFF
- [ ] GIF
- [ ] SVG
- [ ] PSD / Procreate Project Files
- [ ] PDF: Why Is It More Like a Container?
- [ ] Compression, Bit Depth, and Metadata

### ✏️ Volume IV · From Pencil to Print

- [ ] Apple Pencil Input
- [ ] PPI, DPI, and Viewing Distance
- [ ] Bleed, Trim, and Safe Area
- [ ] CMYK Conversion and Soft Proofing
- [ ] RIP, Halftones, and Printing Presses
- [ ] Digital, Offset, Screen, and Riso Printing
- [ ] Postcards, Fine Art Prints, and Publication Delivery

## 🤝 Contribute

Contributions can be large or small. You do not need to write a whole chapter. You might:

- share a hard-won lesson from your own creative practice;
- correct a technical fact, historical claim, formula, or term;
- redraw a diagram that is difficult to understand;
- make any kind of ASCII art that belongs in one of the chapters;
- design a small experiment or art project that readers will want to try;
- smooth out awkward Chinese or English prose;
- ask a question we have not thought of yet.

Start with the [English contribution guide](CONTRIBUTING.en.md). If you want to draft something new, you can also borrow pieces from the [chapter template](CHAPTER_TEMPLATE.md). If Git is unfamiliar, that should not stop you: open an Issue and leave your prose, sketch, references, or idea there. 📬

The Chinese and English editions do not need to match sentence for sentence. They should agree on the facts, but their titles, pacing, humor, and ASCII layouts can take different paths. Natural writing matters more than a visibly faithful translation.

## 📜 License

Unless a file says otherwise, the project’s writing, original ASCII art, teaching exercises, Markdown templates, and other non-software material are licensed under [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE).

You may share, translate, and adapt this material, including for commercial use, as long as you give appropriate credit, describe your changes, and publish the adaptation under the same or a compatible license. Third-party sources, trademarks, software names, and material carrying a different license are not covered by this permission.

---

If a tool has ever made you pause and wonder, **How does this work? What is it actually doing?**—this field guide may be for you.
