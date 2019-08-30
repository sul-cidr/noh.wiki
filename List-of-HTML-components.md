# Level 0

## Text container

```html
<div class="text-container">
  <p>Popular term among the performers for the final shōdan of a play.</p>
  <p>We have used the generic term kiri for the last module of both plays.</p> 
</div>
```

## Introductory table

```html
<div class="introductory-table">
  <div class="introductory-table__element">
    <div class="introductory-table__term">Voice</div>
    <div class="introductory-table__definition">Congruent</div>
  </div>
  <div class="introductory-table__element">
    <div class="introductory-table__term">Percussion</div>
    <div class="introductory-table__definition">Congruent</div>
  </div>
  <div class="introductory-table__element">
    <div class="introductory-table__term">Flute</div>
    <div class="introductory-table__definition">Non-congruent</div>
  </div>
</div>
```

## Content table

```html
<table class="content-table">
  <tr class="content-table__row--header">
    <td class="content-table__column">Row Header Column 1</td>
    <td class="content-table__column">Row Header Column 2</td>
    <td class="content-table__column">Row Header Column 3</td>
  </tr>
  <tr class="content-table__row">
    <td class="content-table__column">Row 1 Column 1</td>
    <td class="content-table__column">Row 1 Column 2</td>
    <td class="content-table__column">Row 1 Column 3</td>
  </tr>
  <tr class="content-table__row">
    <td class="content-table__column">Row 2 Column 1</td>
    <td class="content-table__column">Row 2 Column 2</td>
    <td class="content-table__column">Row 2 Column 3</td>
  </tr>
</table>
```

## Content table extended options

### Width of entire table
```html
<table class="content-table" width="100%">
```
Setting `width="100%"` here will stretch the table to fill the entire content space on the page. Otherwise, the individual columns will only use the minimum amount of horizontal space needed.

### Row header style and beige/white background
```html
 <tr class="content-table__row[--header] [--beige|--white]">
```
`content-table__row--header` will format the row as a header row (beige background, green capitalized text, unique border). Otherwise, use `content-table__row`; if no other class is set, the row colors will alternate beige and white, but these can be set directly by adding a space specifying `--beige` or `--white`, e.g., `content-table__row --beige` or `content-table__row --white`.

### Set column widths by percentage (first row only, applies to entire table)
```html
<td class="content-table__column" width="30%">Column 1 text</td>
<td class="content-table__column" width="70%">Column 2 text</td>
```

### Center or left-justify individual cells
```html
<td class="content-table__column" align="[left|center]">Column 1 text</td>
```

### Set font of individual cells
```html
<td class="content-table__column --greentext">Column 1 text</td>
```
The `--greentext` sets the font to the green, capitalized style. Otherwise, the style defaults to the standard serif font.

### Set background color of individual cells
```html
<td class="content-table__column [--beige|--white]">Column 1 text</td>
```

## Footnotes (using Markdown feature)
- Footnote reference: The format is `[^1]` where the "1" actually can be any string that identifies the footnote. The references will be converted into superscripted numbers in ascending order. **Important:** If the  reference is in an HTML element (usually a `<p>`), then you also must manually edit the enclosing HTML tag to add the attribute `markdown="1"`, e.g., the preceding `<p>` must be changed to `<p markdown="1">`.
- Footnote content: It's best to add the footnote texts at the very end of the document. The footnotes should be separated by a blank line, and each begins with its identifier as above, followed by a colon, e.g., `[^1]:`. **Note** also that it's best to use [Markdown syntax](https://www.markdownguide.org/basic-syntax/) rather than HTML in the footnotes when you want to add italics (surround the words with `*` rather than `<em></em>`), bold (`**`), line breaks (end the line with two blank spaces (&nbsp;&nbsp;), rather than `<br>`), etc.

Example footnotes in Markdown:
```
[^2]: *Yama no ha no kokoro mo shirade yuku tsuki wa uwa no sora nite kage ya taenan*  
      “Will the moon go off into the sky and fade from sight, all unawares of the longing heart at the mountain’s edge?”

[^4]: There is another variation in the Noh play from the poem as quoted in Genji. This one is less significant in that it merely changes *honobono mitsuru to honobono mieshi*. I translated the former version “fading out of view”, but a more explicit version would be something like “which one saw vaguely.” *Honobono mieshi* has less explicit agency, and could be rendered, “which appeared vaguely.”
```

## Image container with background, with optional caption
```html
{% include image.html src="/assets/images/maibataraki.jpg" caption="A dwelling." %}
```

## Image container without background, with optional caption
```html
{% include image-no-background.html src="/assets/images/nohkan-small.jpg" caption="Available at <a href=\"https://nohken.ws.hosei.ac.jp/nohken_material/htmls/index/pages/y17/29.html\">Hōsei University.</a>" %}
```
Note the escaped quotation marks in the caption string. These are needed whenever the caption string for an image container (with or without background) contains double quotes.

## Scalable image with left-justify option (no caption)
```html
{% include image-scalable.html src="/assets/images/infoicon.png" scale="[1-100%]" align="[left|center]" column_size="[small|medium|large]" %}
```
* `align` defaults to `"center"`; setting it to `"left"` moves the image to the left edge of the column; note that the width of the column is specified via `column_size`.
* If `scale` is not set, the image will appear at its actual size. Setting the value from `"1%"` to `"100%"` scales the image to the specified percentage of the enclosing column.
* `column_size` defaults to `"small"`, which is the width of a standard text column, if not specified. This value is most important when using `align="left"`. `"medium"` and `"large"` may be appropriate on pages with wider-than-normal content columns.

## Video container with background
```html
{% include video.html src="http://d7rcwrflqckpu.cloudfront.net/bh626gj8179_sl.mp4" %}
```

## Video container without background
```html
{% include video-no-background.html src="http://d7rcwrflqckpu.cloudfront.net/bh626gj8179_sl.mp4" %}
```

## Audio player within a minicard
Audio player minicards can be added to a set of minicards (within a `<ul class="mini-cards__container">` element) by inserting the following template:
```html
{% include audio-clip.html src="http://d7rcwrflqckpu.cloudfront.net/soundfiles/taiko-yo.m4a" text="yo" %}
```
where a `<li class="mini-cards__element">` would otherwise be used.

## Tabs container

```html
<div class="tabs-container">
  <div class="tabs-container__links">
    <div class="wrapper">
      <div id="unique_tab_group_id_1"></div>
    </div>
  </div>
  <div class="tabs-container__content">
    <div class="wrapper">
      <section title="Tab 1 - Name" id="unique_section_id_1">
        <p>Tab 1 content</p>
      </section>
      <section title="Tab 2 - Name" id="unique_section_id_2">
        <p>Tab 2 content</p>
      </section>
      <section title="Tab 3 - Name" id="unique_section_id_3">
        <p>Tab 3 content</p>
      </section>
    </div>
  </div>
</div>
```
Note that both the ID for the tab container (`unique_tab_group_id_1` in the example) and the tab section IDs (e.g., `unique_section_id_3`) must be unique on that page.

## Linking to a specific tab in a tabs container
```html
<a href="/shimai-dances/#unique_section_id_3">Link to Kokaji-kuse tab section</a>
```

## Linking to a tabs container
```html
<a href="/shimai-dances/#unique_tab_group_id_1">Link to tab group</a>
```

## Example link within text (opens a new tab)
```html
<a href="/hashitomi/kiri/" target="_blank">Link to Hashitomi Kiri</a>
```

## Example links within a video
```html
<a href="/hashitomi/kiri/#startTime=6:40">Link to Hashitomi Kiri (Level 2) @ 6:40</a>
<a href="/hashitomi/#startTime=400">Link to Hashitomi (Level 1) @ 400 seconds (==6:40)</a>
```

## Example link to open a popout video player
```html
<a href="#0" onclick="window.open('/popout/hashitomi/#t=01:30,1:38&autoplay&autoclose', 'new', 'width=640,height=360');">Popout Window</a>
```
The values `autoplay` and `autoclose` are optional.  The timestamps are in the format `t=<startTime>,<finishTime>` -- each is optional, and they will default to the beginning and the end of the video respectively.
Some additional usage notes and caveats are available [here](https://github.com/sul-cidr/noh/pull/409).

# Levels 1 & 2

## Video links

Within any sidebar content, you can link a chunk of text to a specific time in the video using a `<time>` tag. The `datetime` attribute specifies what time the text should jump the video to, while the content of the `title` attribute will show when the user hovers over the text in the browser.

## Tabs - Level 1

```html

<section id="part1" title="Act 1" class="tabbed-narrative">
  <h2>Part II</h2>
  <p>Lorem ipsum dolor sit amet, <time datetime='00:00:30.303' title='00:12:98.987'>consectetur</time> adipisicing
    elit. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.</p>
</section>
<br />
<section id="part2" title="Aikyogen" class="tabbed-narrative">
  <h2>Part II</h2>
  <p>Lorem ipsum dolor sit amet, <time datetime='00:00:30.303' title='00:12:98.987'>consectetur</time> adipisicing
    elit. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.</p>
</section>
```

## Section introduction - Level 2

```html
<div class="section-introduction">
  <div class="section-introduction__term">Plot</div>
  <div class="section-introduction__definition">The conclusion of Genji’s poem. Lady Yūgao asks the priest for his prayers and disappears inside the house.</div>
</div>
<div class="section-introduction">
  <div class="section-introduction__term">Text</div>
  <div class="section-introduction__definition">a sung dialogue between the shite and the jiutai, set in ōnori</div>
</div>
<div class="section-introduction">
  <div class="section-introduction__term">Music</div>
  <div class="section-introduction__definition">Kotsuzumi & ōtsuzumi (strict), nohkan (non-congruent)</div>
</div>
<div class="section-introduction">
  <div class="section-introduction__term">Stage-space</div>
  <div class="section-introduction__definition">Dance-to-text occupying for the most part the three strongest stage positions: Squares 9, 4 and 3.</div>
</div>
```
