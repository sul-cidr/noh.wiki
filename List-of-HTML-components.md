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

## Image container with background
```html
{% include image.html src="/assets/images/maibataraki.jpg" %}
```

## Image container without background
```html
{% include image-no-background.html src="/assets/images/nohkan-small.jpg" %}
```

## Video container with background
```html
{% include video.html src="http://d7rcwrflqckpu.cloudfront.net/bh626gj8179_sl.mp4" %}
```

## Video container without background
```html
{% include video-no-background.html src="http://d7rcwrflqckpu.cloudfront.net/bh626gj8179_sl.mp4" %}
```

## Tabs container

```html
<div class="tabs-container">
  <div class="tabs-container__links">
    <div class="wrapper">
      <div id="tabs"></div>
    </div>
  </div>
  <div class="tabs-container__content">
    <div class="wrapper">
      <section id="tab-1" title="Tab 1 - Name" class="tabbed-narrative">
        <p>Tab 1 content</p>
      </section>
      <section id="tab-2" title="Tab 2 - Name" class="tabbed-narrative">
        <p>Tab 2 content</p>
      </section>
      <section id="tab-3" title="Tab 3 - Name" class="tabbed-narrative">
        <p>Tab 3 content</p>
      </section>
    </div>
  </div>
</div>
```

## example link within text
```html
<a href="/hashitomi/kiri/" target="_blank">Link to Hashitomi Kiri</a>
```

# Levels 1 & 2

## Section introduction - Level 2

```html
<div class="section-introduction">
  <div class="section-introduction__term">Plot</div>
  <div class="section-introduction__definition">The conclusion of Genji’s poem. Lady Yūgao asks the priest for his prayers and disappears inside the house.</div>
</div>
<div class="section-introduction">
  <div class="section-introduction__term">Text</div>
  <div class="section-introduction__definition">a sung dialogue between the shite and the jiutai, set in ōnori</div>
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
