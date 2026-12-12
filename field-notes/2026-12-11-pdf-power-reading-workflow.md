# Field Note: Building PDF Power With Claude: A Small App For The Way I Read

Date: 2026-12-11

![PDF Power in its normal Windows view, displaying the December 2026 cover of COMPUTE!'s Gazette with a black-and-cyan title bar, menus, and reading status.](assets/2026-12-11-pdf-power-reading-workflow/hero.webp)

<!-- podcast-links:start -->
## Listen To This Field Note

This field note is also available as **Season 1, Episode 13** of *The Age We Build*.

- [Listen on the Web](https://podcast.thedavedev.com/episodes/pdf-power-reading-workflow)
- [Watch on YouTube](https://www.youtube.com/watch?v=jGRA9syU8T4)
<!-- podcast-links:end -->

*Original screenshot of the running Windows application. Magazine cover:
COMPUTE! Publications, Inc. The subscription PDF is not redistributed.*

## Summary

I did not want to edit a PDF. I wanted to read one.

I wanted the document to look beautiful on my Windows 11 display, open without
friction, and respond to the keys my hands already expected. A black-and-cyan
interface, very little UI, and a fullscreen mode that left nothing but the PDF.

That became [PDF Power](https://github.com/disbitski/pdf-power), which I built
with **Claude Cowork using Opus 5.5 on High**. It is a small Windows application
for a specific personal workflow: reading PDFs comfortably on a 4K screen at
350% display scaling.

For me, the interesting AI story is the collaboration behind that small
result. I described the reading experience, Claude worked through the
implementation, and the result had to hold up both in technical checks and
in my actual reading. It is a concrete example of the **4Ds: Delegation,
Description, Discernment, and Diligence**.

## Observation

I was using Chrome to view PDFs, and I had tried the Windows viewing options
available to me. They felt sluggish in my workflow and did not give me the
exact keyboard behavior I wanted. That describes my setup and preferences,
not a controlled comparison or a claim that other viewers have no shortcuts.

I did not need another general-purpose document suite. I needed a reader.

My original request to Claude was conversational, but the product brief was
quite concrete. Here is a condensed version of what I asked for, not a
verbatim transcript:

```text
Build PDF Power: a lightweight Windows 11 PDF viewer, with no editing.
My display is 4K at 350% scaling. Open the PDF at best fit.
Use a dark theme with black and cyan colors.
F: fullscreen, showing only the PDF.
Z: zoom in 20% at the current mouse position.
Shift+Z: reset to best fit.
Up/Down: scroll. Left/Right: previous/next page.
Expose those actions in the View menu too.
Include File > Open, Quit, and Print.
Install as a PDF handler so I can choose it for .pdf files.
```

The display, colors, keys, and absence of editing were all part of what
success meant to me.

## Description: The Small Details Were The Product

"Zoom" alone would have been an incomplete requirement. I wanted `Z` to zoom
by 20% around the mouse pointer, so I could enlarge the part of the page I was
looking at. `Shift+Z` needed to bring me back to a useful fit, not leave me
working out how to undo a sequence of zoom steps.

The same distinction applied to the arrow keys. Up and down scroll through
the document; left and right move between pages. Fullscreen means hiding the
title bar, menus, status bar, and scrollbars, rather than only making the
window bigger. The View menu makes the same core actions discoverable when
I do want to use the mouse.

Those choices determine the rhythm of reading. Losing my place during zoom
or repeatedly adjusting a newly opened page pulls attention away from the
content. The theme serves the same goal: black around the page, cyan for the
controls, and the document's own colors left alone. The magazine should
shine through.

That is Description in practice. I did not have to specify every class or
API. I did have to explain what good would look and feel like, including
the constraints a generic request to "make a PDF viewer" would leave open.

## Delegation: Build Around The Machine I Actually Had

Claude's build retrospective describes the next useful decision: inspect the
target environment before choosing a stack. It records that the machine had
no .NET SDK, Visual Studio, or installer-building package, but did have the
.NET Framework compiler and Windows Runtime metadata.

The chosen implementation was a C# Windows Forms application using the
Windows PDF API,
[`Windows.Data.Pdf`](https://learn.microsoft.com/en-us/uwp/api/windows.data.pdf.pdfdocument),
with the compiler and framework already present in that Windows environment.
PDF Power did not need us to invent a new PDF engine or install a new
development stack to serve this particular brief.

The value is in the application around the renderer: how it fits a page,
handles input, schedules rendering, and gets out of the way.

The supplied project build contains an **88,576-byte executable**, roughly
89 KB in decimal units. That is the application binary size, not its runtime
memory use or the size of the Windows components it depends on.

I supplied the purpose, keyboard contract, and visual taste. Claude could
investigate the platform and produce the source, build script, and installer.
I did not need to become a Windows PDF interop expert to describe the reader
I wanted.

AI helped me build the application. There is no model deciding what happens
each time I press a key or turn a page.

## Discernment: The First Working Version Was Not The Finish Line

The build retrospective records problems, changes, and checks. Several of
those decisions are visible in the shipped source.

For example, Claude reports that the PDF engine initially rendered pages
about 1.8 times larger than requested. The fix was to measure the engine's
actual output rather than assume the requested dimensions were authoritative.
The [document renderer](https://github.com/disbitski/pdf-power/blob/e782ba385ae1e62c5080185b4f4d27a3873fc2b1/src/PdfDoc.cs)
contains this small calibration step:

```csharp
const int probe = 200;
using (Bitmap b = RenderRaw(0, probe, probe, RectangleF.Empty))
{
    if (b != null && b.Width > 0)
        unitFactor = b.Width / (double)probe;
}
```

Later requests compensate using that factor: compare actual output with
intended output, then change the implementation.

The 4K and 350% details also made "looks right" more specific. Windows display
scaling and PDF zoom are different controls. The app declares per-monitor DPI
awareness and distinguishes display DPI from page scale. Microsoft's
[high-DPI guidance](https://learn.microsoft.com/en-us/windows/win32/hidpi/high-dpi-desktop-application-development-on-windows)
explains why desktop applications need to handle that distinction deliberately.

The word "lightweight" needed scrutiny too. A tiny executable can still use
a lot of memory. Claude's report records memory reaching roughly **625 MB**
during paging and zooming before the rendering approach changed, and about
**220 MB** in the later test after switching to fixed-size tiles.

The [view implementation](https://github.com/disbitski/pdf-power/blob/e782ba385ae1e62c5080185b4f4d27a3873fc2b1/src/PdfView.cs)
now prioritizes low-resolution page previews and visible 1024-pixel tiles,
then a margin around the view and neighboring pages. The renderer also
requests BMP output and copies bitmap rows rather than relying on the
default PNG hand-off and a large intermediate page array. The report ties
those changes to the responsiveness and memory problems it encountered.

Other fixes were less visible but still part of finishing: a small WinRT
async bridge to make the chosen compiler setup work, a memory-backed path
for PDFs up to 256 MB so they do not stay locked on disk, and handling
landscape printable-area dimensions in the printing code.

Claude reports checking a generated 12-page mixed-size document, a generated
600-page document, hotkeys, page navigation, fullscreen, file replacement,
print preview, and installation. It reports the 600-page file loading and
displaying in about **0.35 seconds**. These are observations from Claude's
build account, not an independently rerun benchmark or a promise for every
PDF and machine. No raw timing or profiler logs accompanied the retrospective.

The technical checks and my own reading serve different purposes. Claude
could exercise mechanics and investigate rendering. I could decide whether
the experience actually felt right for the job that prompted the build.

## A Real Magazine Was The Point

I am a subscriber to [COMPUTE!'s Gazette](https://www.computesgazette.com/), and
the screenshots show me reading its **December 2026 issue**. This is an actual
part of my reading life, not a generated PDF designed to make a demo look good.

The first screenshot shows the normal window: the magazine cover, the small
File and View menus, and the page and zoom information along the bottom. It
lets someone see the utility itself and the real document it is opening.

![PDF Power in fullscreen, displaying the December 2026 cover of COMPUTE!'s Gazette against a dark background without window controls, menus, or a status bar.](assets/2026-12-11-pdf-power-reading-workflow/fullscreen.png)

*The same magazine in fullscreen. The application chrome disappears and the
page becomes the experience. These are original screenshots of the running
Windows application, not generated mockups.*

This lets me judge whether the cover is clear, the UI distracts, or the
application gives the page enough room. The screenshots establish the
visible result, not latency or behavior across every PDF.

The cover artwork and magazine content belong to COMPUTE! Publications, Inc.
The subscription PDF is not distributed with PDF Power. Readers interested
in the magazine can [learn more and subscribe through its official
site](https://www.computesgazette.com/subscribe/).

## Diligence: Finish The Workflow And Keep Its Limits Visible

Registering the app for PDF files was part of my original reading workflow.

The [installer](https://github.com/disbitski/pdf-power/blob/e782ba385ae1e62c5080185b4f4d27a3873fc2b1/installer/install.ps1)
copies the application into my user profile, registers it as a PDF handler,
creates a Start menu shortcut, and adds an uninstall entry. It does not need
administrator privileges.

Offering the app for `.pdf` files is not the same as silently replacing the
default. The installer opens Windows Settings so I can make that choice.

For another reader, the documented starting point is:

```text
Install.cmd
```

It builds the app if necessary and runs the per-user installer on Windows.
Read the source and installation instructions before running it.

The build report also makes two remaining gaps explicit: printing was checked
through **print preview, not a physical printer**, and the password prompt
exists but **password-protected PDFs were not tested**. Those limitations
belong alongside the success story. A working dialog is not the same as
verified support for every document or output device.

The source is now public, the screenshots identify the actual reading
example, and Claude's contribution is explicit. My magazine subscription
does not become a downloadable sample with the app.

## The 4Ds Were The Collaboration, Not A Checklist Afterward

I have written before about
[the 4D framework as a common language](https://github.com/disbitski/real-world-ai-lab/blob/main/field-notes/2026-06-28-4d-framework-common-language.md).
Rick Dakan and Joseph Feller's AI Fluency framework, developed with Anthropic,
gives me a clear way to explain what happened here. The
[official course](https://academy.claude.com/courses/ai-fluency-framework-foundations/the-4d-framework)
describes four connected competencies. This table is my application of them
to PDF Power:

| Competency | What it looked like in this build |
| --- | --- |
| Delegation | I owned the reading problem, scope, taste, and acceptance. Claude investigated the platform and implemented the reader, rendering, and installation workflow. |
| Description | My prompt specified a real display setup, exact key behavior, colors, menus, and a view-only boundary. "Fast and lightweight" became a concrete product brief. |
| Discernment | Claude's report records rendering and memory problems followed by implementation changes and checks. I judged the finished experience while reading a real magazine. |
| Diligence | I keep AI's role visible, distinguish reported measurements from independently verified results, preserve the default-app choice, credit the magazine, and disclose the remaining test gaps. |

The [Description-Discernment loop](https://academy.claude.com/courses/ai-fluency-framework-foundations/the-description-discernment-loop)
is especially useful here: describe the intended result, inspect what comes
back, and refine the work. "A PDF is visible" is not the same acceptance
criterion as "this is the reader I want to spend time in."

Implementation checks and human judgment complemented one another. The goal
came from my reading life; the result had to earn a place there. I am not
retelling every diagnostic in Claude's report as one I personally performed.

## Why It Matters

PDF Power fits a pattern I have already seen in
[MacRes4K](https://github.com/disbitski/real-world-ai-lab/blob/main/field-notes/2026-07-21-building-macres4k-with-codex.md)
and [ShadowProwl](https://github.com/disbitski/real-world-ai-lab/blob/main/field-notes/2026-11-15-shadowprowl-claude-cowork.md):
start with something I actually do, notice the friction, and build a focused
tool around the missing behavior.

This is what I mean by
[AI as a collaboration layer](https://github.com/disbitski/real-world-ai-lab/blob/main/field-notes/2026-06-18-human-ai-interaction.md).
The result does not have to compete with every product in its category to
be worth building. It has to solve the chosen problem well enough that I
prefer using it, with source and documentation another person can inspect.

## Evaluation Ideas

Claude's build checks give us a starting point. These are the checks I would
use to extend that evidence beyond the reported session and my own reading:

- Time cold and warm opens on the same machine with the same PDFs, measuring
  time to a readable first page separately from time to full-resolution detail.
- Repeat the page, zoom, fullscreen, and keyboard checks at 4K and 350%
  scaling, then on another scale and across monitors.
- Test password-protected and malformed files, the over-256-MB loading path,
  and longer navigation sessions while observing total process memory.
- Independently repeat installation, default-app selection, and uninstall;
  verify actual printer output in addition to print preview.

This is a personal build story, not a controlled Chrome comparison, exhaustive
compatibility test, or claim of model superiority. Its evidence is my actual
use, the screenshots, inspectable code, and Claude's attributed build report.

## Sources

- [PDF Power source, installation guide, and screenshots](https://github.com/disbitski/pdf-power)
- [PDF Power implementation reviewed for this note](https://github.com/disbitski/pdf-power/tree/e782ba385ae1e62c5080185b4f4d27a3873fc2b1)
- Anthropic, [Getting started with Claude Cowork](https://claude.com/resources/guides/claude-cowork-product-guide/getting-started)
- Claude Academy, [The 4D Framework](https://academy.claude.com/courses/ai-fluency-framework-foundations/the-4d-framework)
- Claude Academy, [The Description-Discernment loop](https://academy.claude.com/courses/ai-fluency-framework-foundations/the-description-discernment-loop)
- Microsoft, [PdfDocument and Windows.Data.Pdf](https://learn.microsoft.com/en-us/uwp/api/windows.data.pdf.pdfdocument)
- Microsoft, [High-DPI desktop application development](https://learn.microsoft.com/en-us/windows/win32/hidpi/high-dpi-desktop-application-development-on-windows)
- [COMPUTE!'s Gazette](https://www.computesgazette.com/) and [official subscriptions](https://www.computesgazette.com/subscribe/)

## Working Principle

A personal workflow is a real product brief. Describe the experience, delegate
implementation deliberately, discern the result through checks and actual
use, and stay responsible for what you install and share.
