<p align="center"> 
<img src="fluster_promo.png" alt="Fluster: the ultimate note-taking app for students and academics" width="100%">
</p>

<p align="center">
  <b>A research environment for Mac and iPad, built to write a paper about time.</b>
</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/fluster-academic-note-taking/id6782389505"><b>Download free on the App Store</b></a>
  &nbsp;·&nbsp;
  <a href="https://zenodo.org/records/24798002"><b>Read the paper</b></a>
  &nbsp;·&nbsp;
  <a href="https://youtu.be/JzXKVj__TMw">Watch the demo</a>
  &nbsp;·&nbsp;
  <a href="https://flusterapp.com">Website</a>
</p>

Almost 6 years ago, a sentence in a book of Einstein's lectures sent me down a path I haven't left since. I quit my job as a software engineer to follow it full time, and spent much of the next five years homeless while I worked on it. No note-taking app could keep up with the equations, citations and half-finished ideas, so I built one.

The papers are now public, and so is the app.

![The Fluster dashboard on a MacBook](images/mac_dashboard.webp)

## The paper that started it

**What if time isn't a dimension?**

<img src="images/paper_funnel.png" alt="A funnel-shaped surface showing how space is inclined around a mass" width="400" align="right">

Special relativity treats time as a fourth dimension. The paper replaces it with a fourth axis of _space_, $y$, and treats motion as the fundamental rate of change. The Lorentz factor then comes from the slope of a path:

$$
\gamma = \sqrt{1 + (\partial_x y)^2}, \qquad \partial_x y = \beta\gamma
$$

- **Time is a ratio of distances**, not an axis.
- **Every inertial observer recovers the same absolute time.** The relativity of simultaneity becomes a displacement along $y$.
- **Gravity uses the same geometry.** Space flows outward from every mass at the escape velocity, and the space around a non-rotating mass is inclined into $y$ as Flamm's paraboloid, the funnel shown here.
- **The equivalence principle follows** from all matter co-expanding with that flow in the same way.

It is a reformulation of relativity: it keeps the predictions of general relativity and changes the account of what time _is_. The paper also states where the construction stops working and what it hasn't established.

<br clear="all">

![Left: right triangles that grow steeper with speed. Right: the Lorentz factor, slope and clock rate plotted against speed](images/paper_slope.webp)

<p align="center"><i>Faster means steeper. The clock rate, 1/γ, is the cosine of the same angle.</i></p>

### Read it

|                    |                                                                                                                                                                                  |
| :----------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Paper 1**        | [Relativity without a Time Dimension: Absolute Time, Co-expansion along the Flow of Space, and a Positive-Definite Geometry of Gravitation](https://zenodo.org/records/24798002) |
| **Paper 2**        | [Time as a Measure of Motion: A Shared Now, Gravitational Waves, and Electric Charge as a Flow of Space](https://zenodo.org/records/24804406)                                    |
| **Check the math** | [`alpha-omega-gravity`](https://pypi.org/project/alpha-omega-gravity/), a symbolic Python package                                                                                |
| **Play with it**   | [Paper Explorer](https://github.com/flusterIO/aog_explorer/releases), a Mac app that puts sliders on the ideas                                                                   |

Both papers are preprints. If you think the argument breaks somewhere, I'd like to hear where.

![The Paper Explorer app showing an interactive 3D view of curved space](images/paper_explorer.webp)

## What Fluster has become

Fluster began as a place to keep my notes. **Version 1.2** is a place to do the work: write, calculate, plot, read, record, study and present without leaving the app.

### Notes that do the math

<table>
  <tr>
    <td width="50%"><img src="images/mac_symbolic_math.webp" alt="Symbolic math and a 3D saddle plot beside their source"></td>
    <td width="50%"><img src="images/mac_plot.webp" alt="A note about time with an interactive 3D plot"></td>
  </tr>
</table>

- **Symbolic math:** derivatives, integrals, limits, series and equation solving, typeset in your note.
- **Numerical tools:** NumPy-style array math, statistics, linear algebra, physics, and [over 500 physical constants and unit conversions](https://flusterapp.com/blog/by_path/docs/math/overview).
- **Interactive 2D and 3D plots**, drawn from a function or your own data.
- **Datasets:** import CSV and TSV files for tables and plots. Open notes update when the data changes.

This is all it takes to differentiate a function inside a note:

```tsx
<Logic render="both">let x = sym("x"); (x ** 2 * sin(x)).diff(x)</Logic>
```

### A native editor

<table>
  <tr>
    <td width="50%"><img src="images/mac_editor.webp" alt="The Ghostty-based editor and live preview on a MacBook"></td>
    <td width="50%"><img src="images/ipad_editor.webp" alt="The same editor and preview on an iPad"></td>
  </tr>
</table>

- **A Ghostty-powered editor** on Mac and iPad, with completions, syntax highlighting and context-aware snippets. It's experimental for now, so turn it on in Settings.
- **Modal editing** through an embedded version of Helix.
- **Built-in documentation:** type `Docs??` on its own line in any note.

### Paper, PDFs and recordings

<table>
  <tr>
    <td width="50%"><img src="images/ipad_paper.webp" alt="Drawing by hand on an iPad"></td>
    <td width="50%"><img src="images/mac_pdf.webp" alt="Reading a PDF beside a note"></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/mac_audio.webp" alt="Recording audio while writing a note with a 3D lunar module"></td>
    <td width="50%"><img src="images/mac_presentation.webp" alt="A slide with an interactive 3D surface plot"></td>
  </tr>
</table>

- **Handwriting:** multi-page paper that sits beside your typed note, or inside it.
- **Bibliography and PDFs:** cite sources in your notes, then attach, annotate and extract text from the papers themselves.
- **Lecture recordings:** record, transcribe and link to the exact moment something was said.
- **Images, video and 3D models**, including object capture on iPad.
- **Presentations:** interactive slides, written in the same syntax as your notes.

### AI that knows your notes

- **An assistant that works with your research:** notes, images, transcripts, 3D models and handwriting.
- **Your choice of model:** Claude, Gemini or a local model, chosen for each feature. You can keep every feature local-only.
- **Flashcards and quizzes** made from a note or any subject, with your progress tracked on the Study page.

### Find it again

Search the full text of your notes, or browse by tag, topic, subject and citation.

## Conundrum, the engine underneath

![Conundrum rendering a plot and slides in a terminal](images/mac_cli.webp)

[**Conundrum**](https://github.com/flusterIO/conundrum) is the language Fluster notes are written in: Markdown, extended with components, math and live code, and compiled in Rust. It's now its own project, with its own [command-line app](https://crates.io/crates/conundrum_cli) that renders math, plots, diagrams and slideshows in your terminal.

## What's next

**In development now**

- [ ] **Connect to Claude:** let Claude search your library, write notes and make flashcards directly in Fluster
- [ ] **Zotero:** import your references once, or keep them in sync
- [ ] **Kanban boards** for papers, projects and deadlines
- [ ] **Reusable code modules** shared between notes

**Further out**

- [ ] Jupyter support
- [ ] Typst editing
- [ ] Right-to-left text for Arabic and Hebrew

## Support the work

Fluster is free, and I build it independently. If it helps you, or you'd like to see where the physics goes, you can [support me on Patreon](https://www.patreon.com/uhlittlelessdum/about), [leave a review on the App Store](https://apps.apple.com/us/app/fluster-academic-note-taking/id6782389505), or share the paper with someone who will argue with it.

<p align="center">
  <a href="https://flusterapp.com/blog">Blog</a>
  &nbsp;·&nbsp;
  <a href="https://discord.gg/FUA88wwqUM">Discord</a>
  &nbsp;·&nbsp;
  <a href="https://www.reddit.com/r/Fluster_app/">Reddit</a>
  &nbsp;·&nbsp;
  <a href="https://bsky.app/profile/flusterio.bsky.social">Bluesky</a>
  &nbsp;·&nbsp;
  <a href="https://x.com/fluster_app">X</a>
</p>
