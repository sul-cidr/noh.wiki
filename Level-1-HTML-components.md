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