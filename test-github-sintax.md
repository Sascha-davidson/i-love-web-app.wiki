<code style="color : name_color">text</code>
<p style="color : name_color">text</p>


<code style="color : orange">text</code>

# Headings

# large title

## midium title

### small title

# Styling text
**bold text** or __bold text__

*itelic text* or _itelic text_

**Bolt Text en _nested itelic_**

***All bold and itelic***

this is a <sub>subscript</sub> text

this is a <sup>superscript</sup> text

~~this was a mistake~~

> quote text

`git status`

```
code
```

# supported color models

HEX `#RRGGBB` | `#0969DA`

RGB `rgb(R,G,B)` | `rgb(9, 105, 218)`

HSL `hsl(H,S,L)` | `hsl(212, 92%, 45%)`

> Note:
> 
> A supported color model cannot have any leading or trailing spaces within the backticks.
> The visualization of the color is only supported in issues, pull requests, and discussions.

# Links

link kan in een [text](Url) line 

### reletive link baced on where it is

[Contribution guidelines for this project](docs/CONTRIBUTING.md)

# images

![Alt text](URL)

<img src="" alt="" width=" height="">

### prefered thema

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/25423296/163456776-7f95b81a-f1ed-45f7-b7ab-8fa810d529fa.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
  <img alt="Shows an illustrated sun in light mode and a moon with stars in dark mode." src="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
</picture>

# List
### unordered list

* List item
* List item
* * sub List item
* * sub List item
* * sub List item
* List item

- List item
* List item 
+ List item

### orderd list

1. James Madison
2. James Monroe
3. John Quincy Adams

### nested list

* First list item
   - First nested list item
     - Second nested list item

1. First list item
   - First nested list item
     - Second nested list item

# horizontal ruler
***

# Task list
- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:

# Alerts
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

# hidding comment with code
<!-- This content will not appear in the rendered Markdown -->

# Footnotes
footnotes wil always be renderd at the bottom

Here is a simple footnote[^1].

A footnote can also have multiple lines[^2].

[^1]: My reference.
[^2]: To add line breaks within a footnote, prefix new lines with 2 spaces.
  This is a second line.
