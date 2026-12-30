# Glass frame look: reference

Everything from Look 4, Glass frame (Adyn Bobrowsky, videographer): colors, fonts, templates, words, images, layout and page code.

Contents: [Colors](#colors) · [Fonts](#fonts) · [Templates](#templates) · [Words](#words) · [Images](#images) · [Layout](#layout) · [Full page code](#full-page-code)

## Colors

The page only uses black, white and grey, so the photos bring the color.

| Color | Name | Used for |
| --- | --- | --- |
| `#060607` | Background | The whole page |
| `#F4F3EF` | Name | The giant ADYN BOBROWSKY |
| `#F2F2F0` | Main text | Headings, menu, labels |
| `#C4C6CB` | Body text | Paragraphs and captions |

### See-through whites

Lines and glass are white at low strength over the black. Use the solid match where see-through colors are not possible.

| See-through | Solid match | Used for |
| --- | --- | --- |
| `rgba(255,255,255,0.09)` | `#1C1C1D` | Background lines |
| `rgba(255,255,255,0.2)` | `#383839` | Card edge |
| `rgba(255,255,255,0.25)` | `#444445` | Line under headings |
| `rgba(255,255,255,0.3)` | `#515151` | Header frame |
| `rgba(255,255,255,0.4)` | `#6A6A6A` | Button edge |
| `rgba(255,255,255,0.45)` | `#767677` | Double lines |
| `rgba(255,255,255,0.55)` | `#8F8F8F` | Card edge when touched, logo ring |
| `rgba(255,255,255,0.75)` | `#C1C1C1` | Bright top edge of the glass |

## Fonts

| Font | Used for |
| --- | --- |
| Bodoni Moda | Headings and the giant name, medium 500 |
| Courier Prime | Paragraphs, menu and labels, regular 400 |
| Pinyon Script | The AB logo only, regular 400 |

Paste this in the page's `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:opsz,wght@6..96,500;6..96,700&family=Courier+Prime&family=Pinyon+Script&display=swap">
```

## Templates

Each piece works by itself on a black background (`#060607`). They need the font code above.

### Glass card

The main building block. Lifts and shines when touched.

```html
<style>
.glass{position:relative;overflow:hidden;padding:24px;border-radius:18px;border:1px solid rgba(255,255,255,.2);color:#f2f2f0;background:linear-gradient(160deg,rgba(255,255,255,.1),rgba(255,255,255,.01) 40%,rgba(255,255,255,.06));-webkit-backdrop-filter:blur(2px) saturate(180%) brightness(1.2);backdrop-filter:blur(2px) saturate(180%) brightness(1.2);box-shadow:inset 0 1px 1px rgba(255,255,255,.75),inset 0 -1px 1px rgba(255,255,255,.3),inset 0 0 34px rgba(255,255,255,.07),0 30px 60px rgba(0,0,0,.6);transition:transform .5s cubic-bezier(.3,2,.5,1),border-color .3s}
.glass:after{content:"";position:absolute;inset:0;pointer-events:none;background:linear-gradient(112deg,transparent 30%,rgba(255,255,255,.2) 42%,transparent 43%,transparent 47%,rgba(255,255,255,.08) 56%,transparent 66%);background-size:250% 100%;background-position:85% 0;transition:background-position .9s}
.glass:hover{transform:translateY(-12px);border-color:rgba(255,255,255,.55)}
.glass:hover:after{background-position:10% 0}
.glass h3{margin:0 0 8px;font:500 28px 'Bodoni Moda',serif}
.glass p{margin:0;font:14px/1.6 'Courier Prime',monospace;color:#c4c6cb}
</style>
<div class="glass">
  <h3>Card title</h3>
  <p>One line about this project.</p>
</div>
```

### Section heading

Double line above, thin line below, small label on the right.

```html
<style>
.heading{display:flex;justify-content:space-between;align-items:flex-end;flex-wrap:wrap;gap:8px;padding:14px 4px;color:#f2f2f0;border-top:3px double rgba(255,255,255,.45);border-bottom:1px solid rgba(255,255,255,.25)}
.heading h2{margin:0;font:500 40px/1.2 'Bodoni Moda',serif}
.heading span{font:11px 'Courier Prime',monospace;letter-spacing:.2em;text-transform:uppercase}
</style>
<div class="heading">
  <h2>The work so far</h2>
  <span>Section A</span>
</div>
```

### Menu bar with round logo

Initials in script inside a double ring.

```html
<style>
.bar{display:flex;align-items:center;gap:28px;padding:6px 14px;border:1px solid rgba(255,255,255,.3)}
.bar a{display:inline-flex;align-items:center;min-height:44px;color:#f2f2f0;text-decoration:none;font:11px 'Courier Prime',monospace;letter-spacing:.16em;text-transform:uppercase}
.bar div{flex:1;display:flex;flex-wrap:wrap;justify-content:space-between;gap:0 12px}
.bar .logo{flex:none;justify-content:center;width:54px;height:54px;margin:4px 0;font:36px/1 'Pinyon Script',cursive;letter-spacing:0;text-transform:none;border:1px solid rgba(255,255,255,.55);border-radius:50%;outline:1px solid rgba(255,255,255,.22);outline-offset:3px}
.bar .logo span+span{margin:12px 0 0 -8px}
</style>
<nav class="bar">
  <a class="logo" href="#top" aria-label="Back to top"><span>A</span><span>B</span></a>
  <div><a href="#work">Work</a><a href="#about">About</a><a href="#contact">Contact</a></div>
</nav>
```

### Pill buttons

Used for email and WhatsApp.

```html
<style>
.pills{display:flex;flex-wrap:wrap;justify-content:center;gap:12px}
.pills a{display:inline-flex;align-items:center;min-height:44px;padding:0 22px;color:#f2f2f0;text-decoration:none;font:11px 'Courier Prime',monospace;letter-spacing:.2em;text-transform:uppercase;border:1px solid rgba(255,255,255,.4);border-radius:99px;background:rgba(0,0,0,.35);transition:background .3s,transform .4s cubic-bezier(.3,2,.5,1)}
.pills a:hover{background:rgba(255,255,255,.16);transform:translateY(-5px)}
</style>
<div class="pills">
  <a href="#work">See the work</a>
  <a href="#contact">Get in touch</a>
</div>
```

### Giant stretched name

Both lines stretch to the full width, whatever the word.

```html
<style>
.name{margin:0;container-type:inline-size}
.name svg{display:block;width:100%;height:36cqw;overflow:visible;fill:#f4f3ef;font:500 100px 'Bodoni Moda',serif}
.name svg+svg{height:19cqw;margin-top:3cqw}
</style>
<h1 class="name" aria-label="Adyn Bobrowsky">
  <svg viewBox="0 -74 290 76" preserveAspectRatio="none" aria-hidden="true"><text textLength="290" lengthAdjust="spacingAndGlyphs">ADYN</text></svg>
  <svg viewBox="0 -74 670 76" preserveAspectRatio="none" aria-hidden="true"><text textLength="670" lengthAdjust="spacingAndGlyphs">BOBROWSKY</text></svg>
</h1>
```

### Photo group

One wide photo over three tall ones. Swap in your own files.

```html
<style>
.photos img{display:block;width:100%;object-fit:cover;border-radius:10px;filter:brightness(.95);transition:transform .4s cubic-bezier(.3,2,.5,1),filter .3s}
.photos img:hover{transform:translateY(-6px);filter:brightness(1.2)}
.photos>img{aspect-ratio:2576/944}
.photos div{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin-top:8px}
.photos div img{aspect-ratio:3/4}
</style>
<div class="photos">
  <img src="images/newyork-street.jpg" alt="A long New York street lined with brick buildings">
  <div>
    <img src="images/newyork-arch.jpg" alt="Washington Square Arch in winter">
    <img src="images/newyork-saks.jpg" alt="The lit Saks sign at night">
    <img src="images/newyork-vessel.jpg" alt="Stacked staircases of the Vessel">
  </div>
</div>
```

## Words

### Menu

Work  
About  
Contact

### Header

Vol. I, No. 1  
Adyn Bobrowsky  
Videographer  
Real moments, filmed with care.  
Scroll for the work ↓

### Work heading

The work so far  
Section A

### Will & Sommer

Will & Sommer  
The Josephs · from getting ready to cutting the cake.

### New York

New York  
Streets, lights and architecture around the city.

### Disney

Disney  
Personal work from the parks, day and night.

### About heading

The movie in my head  
Section B

### About me

About me

For as long as I can remember, I’ve always loved making movies in my head. I play out everything before it exists: the lighting, the angle, the music.

Taking that vision, the one trapped in my head, and slowly releasing it shot by shot until it’s brought into the world.

That’s what I want to do with your story. Picture it, film it and hand it back to you the way it felt.

### Contact

Have a memory to capture?  
Tell me about it.  
abobrowskybvs@gmail.com  
WhatsApp 954-422-0323

## Images

The pictures are in the `images` folder next to this file. They are the untouched files; the page brightens or darkens some of them.

| File | Size | Used in | Description |
| --- | --- | --- | --- |
| [camera-drawing-phone.png](images/camera-drawing-phone.png) | 1170 × 1410 | Header, on phones | Hand-drawn diagram of a phone camera taken apart, with its parts labeled |
| [camera-drawing-wide.png](images/camera-drawing-wide.png) | 2480 × 1080 | Header, on computers | Hand-drawn diagram of a phone camera taken apart, with its parts labeled |
| [wedding-cake.jpg](images/wedding-cake.jpg) | 1600 × 900 | Work, Will & Sommer, big photo | Will and Sommer cutting their wedding cake |
| [wedding-mirror.jpg](images/wedding-mirror.jpg) | 960 × 540 | Work, Will & Sommer | The bride smiling into a hand mirror |
| [wedding-card.jpg](images/wedding-card.jpg) | 960 × 540 | Work, Will & Sommer | A card reading The Josephs among flowers |
| [wedding-bridesmaids.jpg](images/wedding-bridesmaids.jpg) | 960 × 540 | Work, Will & Sommer | The bride laughing with her bridesmaids |
| [wedding-seated.jpg](images/wedding-seated.jpg) | 960 × 540 | Work, Will & Sommer | The couple seated during the celebration |
| [wedding-party-stairs.jpg](images/wedding-party-stairs.jpg) | 960 × 540 | Work, Will & Sommer | The couple with their wedding party by the stairs |
| [wedding-laughing.jpg](images/wedding-laughing.jpg) | 960 × 540 | Work, Will & Sommer | The couple laughing together at the reception |
| [newyork-street.jpg](images/newyork-street.jpg) | 1800 × 660 | Work, New York, big photo | A long New York street lined with brick buildings |
| [newyork-arch.jpg](images/newyork-arch.jpg) | 900 × 1200 | Work, New York | Washington Square Arch in winter |
| [newyork-saks.jpg](images/newyork-saks.jpg) | 900 × 1200 | Work, New York | The lit Saks sign at night |
| [newyork-vessel.jpg](images/newyork-vessel.jpg) | 900 × 1200 | Work, New York | Stacked staircases of the Vessel |
| [disney-tower.jpg](images/disney-tower.jpg) | 1800 × 1350 | Work, Disney, big photo | The Hollywood Tower Hotel lit up under a full moon |
| [disney-castle.jpg](images/disney-castle.jpg) | 900 × 1200 | Work, Disney | Cinderella Castle above the crowd |
| [disney-station.jpg](images/disney-station.jpg) | 900 × 1200 | Work, Disney | The railroad station clock tower |
| [disney-spaceship-earth.jpg](images/disney-spaceship-earth.jpg) | 900 × 1200 | Work, Disney | Spaceship Earth glowing green at night |
| [adyn-portrait.jpg](images/adyn-portrait.jpg) | 1570 × 1725 | About | Black and white portrait of Adyn smiling, chin resting on his hands |
| [contact-phone-camera.jpg](images/contact-phone-camera.jpg) | 640 × 359 | Contact, faded behind the card | A person filming on a phone (decorative) |

![Hand-drawn diagram of a phone camera taken apart, with its parts labeled](images/camera-drawing-phone.png)

![Hand-drawn diagram of a phone camera taken apart, with its parts labeled](images/camera-drawing-wide.png)

![Will and Sommer cutting their wedding cake](images/wedding-cake.jpg)

![The bride smiling into a hand mirror](images/wedding-mirror.jpg)

![A card reading The Josephs among flowers](images/wedding-card.jpg)

![The bride laughing with her bridesmaids](images/wedding-bridesmaids.jpg)

![The couple seated during the celebration](images/wedding-seated.jpg)

![The couple with their wedding party by the stairs](images/wedding-party-stairs.jpg)

![The couple laughing together at the reception](images/wedding-laughing.jpg)

![A long New York street lined with brick buildings](images/newyork-street.jpg)

![Washington Square Arch in winter](images/newyork-arch.jpg)

![The lit Saks sign at night](images/newyork-saks.jpg)

![Stacked staircases of the Vessel](images/newyork-vessel.jpg)

![The Hollywood Tower Hotel lit up under a full moon](images/disney-tower.jpg)

![Cinderella Castle above the crowd](images/disney-castle.jpg)

![The railroad station clock tower](images/disney-station.jpg)

![Spaceship Earth glowing green at night](images/disney-spaceship-earth.jpg)

![Black and white portrait of Adyn smiling, chin resting on his hands](images/adyn-portrait.jpg)

![A person filming on a phone](images/contact-phone-camera.jpg)

## Layout

- **Order:** header, work, about, contact.
- **Header:** thin frame 14px in from the edges. Menu, date line, camera drawing, giant name, then three facts. At least 990px tall on phones, 1230px on computers.
- **Sections:** 40px above and below. 16px sides on phones, 14px on computers.
- **Headings:** 40px on phones, 7% of the page width on computers. Card titles 28px, then 40px.
- **Text:** 14px. About text 16px on phones, 20px on computers. Small labels 11px capitals, spaced out.
- **Glass cards:** 18px round corners, 10px padding, 18px between cards.
- **Photos:** 10px round corners. 8px gaps on phones, 10px on computers.
- **Will & Sommer:** one 16:9 photo, then six small ones, 2 across on phones and 3 across on computers.
- **New York:** one very wide photo (2576 by 944), then three tall 3:4 photos.
- **Disney:** one 16:9 photo, then three tall 3:4 photos.
- **About:** portrait above the text card on phones, side by side on computers.
- **Contact:** centered card, with the phone photo faded behind it. On computers that photo sits to the right.
- **Background:** faint vertical lines split the page into four columns.

## Full page code

### Blank version

The same design with placeholder words and grey photo boxes.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>First Last</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:opsz,wght@6..96,500;6..96,700&family=Courier+Prime&family=Pinyon+Script&display=swap">
<style>
/* Base */
body{margin:0;background:#060607}
.d{container-type:inline-size;position:relative;overflow:hidden;background:#060607;color:#f2f2f0;font-family:'Courier Prime',Courier,monospace}
.d *{box-sizing:border-box}
.d h1,.d h2,.d h3{font-family:'Bodoni Moda',serif;font-weight:500;margin:0}
.d h2{font-size:clamp(40px,8cqw,88px);margin-bottom:24px}
.d h3{font-size:28px;margin:16px 8px 6px}
.d p{margin:0;line-height:1.6;font-size:14px;color:#c4c6cb}
.d a{display:inline-flex;align-items:center;min-height:44px;color:#f2f2f0;text-decoration:none;font-size:11px;letter-spacing:.2em;text-transform:uppercase}

/* Faint vertical lines behind the page */
.d:before{content:"";position:absolute;inset:0 14px;pointer-events:none;background:repeating-linear-gradient(90deg,rgba(255,255,255,.09) 0 1px,transparent 1px calc(25% - .25px));border-right:1px solid rgba(255,255,255,.09)}

/* Header: thin frame, menu, date line, big name, three facts */
.d .hero{position:relative;display:flex;flex-direction:column;min-height:990px;padding:14px;overflow:hidden}
.d .art{position:absolute;top:112px;left:14px;width:calc(100% - 28px);height:auto;filter:brightness(.9);mix-blend-mode:lighten;pointer-events:none}
.d .art.w{display:none}
.d .frame{position:relative;flex:1;display:flex;flex-direction:column;border:1px solid rgba(255,255,255,.3)}
.d nav{display:flex;justify-content:space-between;align-items:center;gap:28px;padding:6px 14px;border-bottom:1px solid rgba(255,255,255,.3)}
.d nav div{flex:1;display:flex;justify-content:space-between;gap:16px}
.d nav .mono{flex:none;justify-content:center;width:54px;height:54px;margin:4px 0;font-family:'Pinyon Script',cursive;font-size:36px;line-height:1;letter-spacing:0;text-transform:none;border:1px solid rgba(255,255,255,.55);border-radius:50%;outline:1px solid rgba(255,255,255,.22);outline-offset:3px}
.d nav .mono span+span{margin:12px 0 0 -8px}
.d .date{display:flex;justify-content:center;padding:8px 14px;font-size:11px;letter-spacing:.16em;text-transform:uppercase;border-bottom:3px double rgba(255,255,255,.45)}
.d .mast{margin:auto 0 0;padding:0 10px 14px}
.d .mast svg{display:block;width:100%;overflow:visible;fill:#f4f3ef;font:500 100px 'Bodoni Moda',serif}
.d .mast .a{height:44cqw}
.d .mast .b{height:19cqw;margin-top:3cqw}
.d .foot{display:grid;border-top:3px double rgba(255,255,255,.45)}
.d .foot span{padding:12px 14px;font-size:13px;border-bottom:1px solid rgba(255,255,255,.22);border-right:1px solid rgba(255,255,255,.22)}

/* Sections and their headings */
.d .s{position:relative;isolation:isolate;max-width:1180px;margin:0 auto;padding:40px 16px}
.d .s p{margin:0 8px 8px}
.d .hd{display:flex;justify-content:space-between;align-items:flex-end;flex-wrap:wrap;gap:8px;padding:14px 4px;margin-bottom:22px;border-top:3px double rgba(255,255,255,.45);border-bottom:1px solid rgba(255,255,255,.25)}
.d .hd h2{margin:0}
.d .hd span{font-size:11px;letter-spacing:.2em;text-transform:uppercase}
.d .two{display:grid;gap:18px;margin-top:18px}

/* Glass card */
.d .g{position:relative;overflow:hidden;height:100%;padding:10px;border-radius:18px;border:1px solid rgba(255,255,255,.2);background:linear-gradient(160deg,rgba(255,255,255,.1),rgba(255,255,255,.01) 40%,rgba(255,255,255,.06));-webkit-backdrop-filter:blur(2px) saturate(180%) brightness(1.2);backdrop-filter:blur(2px) saturate(180%) brightness(1.2);box-shadow:inset 0 1px 1px rgba(255,255,255,.75),inset 0 -1px 1px rgba(255,255,255,.3),inset 0 0 34px rgba(255,255,255,.07),0 30px 60px rgba(0,0,0,.6);transition:transform .5s cubic-bezier(.3,2,.5,1),border-color .3s}
.d .g:after{content:"";position:absolute;inset:0;pointer-events:none;background:linear-gradient(112deg,transparent 30%,rgba(255,255,255,.2) 42%,transparent 43%,transparent 47%,rgba(255,255,255,.08) 56%,transparent 66%);background-size:250% 100%;background-position:85% 0;transition:background-position .9s}
.d .g:hover,.d .g:active{transform:translateY(-12px);border-color:rgba(255,255,255,.55)}
.d .g:hover:after,.d .g:active:after{background-position:10% 0}

/* Photos */
.d .lead,.d .shots img,.d .pano,.d .trio img{display:block;width:100%;object-fit:cover;border-radius:10px;transition:transform .4s cubic-bezier(.3,2,.5,1),filter .3s}
.d .lead,.d .shots img{aspect-ratio:16/9;filter:brightness(1.15)}
.d .shots{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin-top:8px}
.d .shots img:hover{transform:translateY(-6px);filter:brightness(1.4)}
.d .pano,.d .trio img{filter:brightness(.95)}
.d .pano{aspect-ratio:2576/944}
.d .pano.wide{aspect-ratio:16/9}
.d .trio{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin-top:8px}
.d .trio img{aspect-ratio:3/4}
.d .pano:hover,.d .trio img:hover{transform:translateY(-6px);filter:brightness(1.2)}

/* About and contact */
.d .pt{display:block;width:100%;height:auto;margin-top:-20px;mix-blend-mode:lighten;filter:brightness(1.3)}
.d #about p{font-size:16px;margin-bottom:14px}
.d .bc{position:absolute;z-index:-1;top:50%;left:0;right:0;width:100%;max-width:640px;height:auto;margin:auto;transform:translateY(-50%);pointer-events:none;filter:grayscale(1) brightness(.45) contrast(1.1);-webkit-mask-image:radial-gradient(closest-side,#000 60%,transparent);mask-image:radial-gradient(closest-side,#000 60%,transparent)}
.d .ask{padding:30px 20px;text-align:center}
.d .ways{display:flex;flex-wrap:wrap;justify-content:center;gap:12px;margin-top:16px}
.d .ways a{padding:0 22px;border:1px solid rgba(255,255,255,.4);border-radius:99px;background:rgba(0,0,0,.35);transition:background .3s,transform .4s cubic-bezier(.3,2,.5,1)}
.d .ways a:hover{background:rgba(255,255,255,.16);transform:translateY(-5px)}
.d .ways a.mail{text-transform:none;letter-spacing:.04em;font-size:13px}

/* Computer width (800px and up) */
@container (min-width:800px){
.d .hero{min-height:1230px}
.d .art.m{display:none}
.d .art.w{display:block}
.d .mast .a{height:24cqw}
.d .mast .b{height:12cqw;margin-top:2cqw}
.d .foot{grid-template-columns:repeat(3,minmax(0,1fr))}
.d .s{max-width:none;padding:40px 14px}
.d h2{font-size:7cqw}
.d h3{font-size:40px}
.d .shots{grid-template-columns:repeat(3,minmax(0,1fr))}
.d .shots,.d .trio{gap:10px;margin-top:10px}
.d #about{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));column-gap:18px}
.d #about .hd{grid-column:1/-1}
.d #about .two{margin:0;align-self:center}
.d #about p{font-size:20px}
.d .bc{left:auto;right:30px;margin:0;width:640px}
}

/* Cards rise in as you scroll */
.d .in{animation:up .9s cubic-bezier(.2,.8,.2,1) backwards}
@keyframes up{from{opacity:0;transform:translateY(70px) scale(.96)}}
@media (prefers-reduced-motion:reduce){.d *,.d *:before,.d *:after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="d" id="top">
<header class="hero">
<img class="art m" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1170 1410'%3E%3Crect width='100%25' height='100%25' fill='%23060607'/%3E%3C/svg%3E" alt="Describe this photo">
<img class="art w" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 2480 1080'%3E%3Crect width='100%25' height='100%25' fill='%23060607'/%3E%3C/svg%3E" alt="Describe this photo">
<div class="frame">
<nav><a class="mono" href="#top" aria-label="FL, back to top"><span>F</span><span>L</span></a>
<div><a href="#work">Work</a><a href="#about">About</a><a href="#contact">Contact</a></div></nav>
<div class="date"><span>Vol. I, No. 1</span></div>
<h1 class="mast" aria-label="First Last">
<svg class="a" viewBox="0 -74 290 76" preserveAspectRatio="none" aria-hidden="true"><text textLength="290" lengthAdjust="spacingAndGlyphs">FIRST</text></svg>
<svg class="b" viewBox="0 -74 670 76" preserveAspectRatio="none" aria-hidden="true"><text textLength="670" lengthAdjust="spacingAndGlyphs">LASTNAME</text></svg></h1>
<div class="foot"><span>What you do</span><span>One line about how you do it.</span><span>Scroll for the work ↓</span></div></div>
</header>
<section class="s" id="work">
<div class="hd">
<h2>The work so far</h2><span>Section A</span></div>
<div class="r">
<div class="g">
<img class="lead" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1600 900'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<div class="shots">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 960 540'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 960 540'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 960 540'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 960 540'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 960 540'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 960 540'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo"></div>
<h3>Project one</h3>
<p>One line about this project.</p></div></div>
<div class="two">
<div class="r">
<div class="g">
<img class="pano" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1800 660'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<div class="trio">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 900 1200'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 900 1200'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 900 1200'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo"></div>
<h3>Project two</h3>
<p>One line about this project.</p></div></div>
<div class="r">
<div class="g">
<img class="pano wide" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1800 1350'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<div class="trio">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 900 1200'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 900 1200'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 900 1200'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo"></div>
<h3>Project three</h3>
<p>One line about this project.</p></div></div></div>
</section>
<section class="s" id="about">
<div class="hd">
<h2>About<br>headline</h2><span>Section B</span></div>
<img class="pt" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1570 1725'%3E%3Crect width='100%25' height='100%25' fill='%2326262a'/%3E%3C/svg%3E" alt="Describe this photo">
<div class="two">
<div class="r">
<div class="g">
<h3>About me</h3>
<p>First paragraph: who you are.</p>
<p>Second paragraph: how you work.</p>
<p>Third paragraph: what they get.</p></div></div></div>
</section>
<section class="s" id="contact">
<img class="bc" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 640 359'%3E%3Crect width='100%25' height='100%25' fill='%23060607'/%3E%3C/svg%3E" alt="Describe this photo">
<div class="r">
<div class="g ask">
<h2>A question<br>for them?</h2>
<p>Tell me about it.</p>
<div class="ways"><a class="mail" href="mailto:you@example.com" target="_blank" rel="noopener">you@example.com</a><a href="https://wa.me/15555550100" target="_blank" rel="noopener">WhatsApp 555-555-0100</a></div></div></div>
</section>
</div>
<script>
const io = new IntersectionObserver(es => es.forEach(e => {
  if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); }
}));
document.querySelectorAll('.r').forEach(n => io.observe(n));
</script>
</body>
</html>
```

### Adyn's version

With the real words and photos. Keep the `images` folder next to the page.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Adyn Bobrowsky</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:opsz,wght@6..96,500;6..96,700&family=Courier+Prime&family=Pinyon+Script&display=swap">
<style>
/* Base */
body{margin:0;background:#060607}
.d{container-type:inline-size;position:relative;overflow:hidden;background:#060607;color:#f2f2f0;font-family:'Courier Prime',Courier,monospace}
.d *{box-sizing:border-box}
.d h1,.d h2,.d h3{font-family:'Bodoni Moda',serif;font-weight:500;margin:0}
.d h2{font-size:clamp(40px,8cqw,88px);margin-bottom:24px}
.d h3{font-size:28px;margin:16px 8px 6px}
.d p{margin:0;line-height:1.6;font-size:14px;color:#c4c6cb}
.d a{display:inline-flex;align-items:center;min-height:44px;color:#f2f2f0;text-decoration:none;font-size:11px;letter-spacing:.2em;text-transform:uppercase}

/* Faint vertical lines behind the page */
.d:before{content:"";position:absolute;inset:0 14px;pointer-events:none;background:repeating-linear-gradient(90deg,rgba(255,255,255,.09) 0 1px,transparent 1px calc(25% - .25px));border-right:1px solid rgba(255,255,255,.09)}

/* Header: thin frame, menu, date line, big name, three facts */
.d .hero{position:relative;display:flex;flex-direction:column;min-height:990px;padding:14px;overflow:hidden}
.d .art{position:absolute;top:112px;left:14px;width:calc(100% - 28px);height:auto;filter:brightness(.9);mix-blend-mode:lighten;pointer-events:none}
.d .art.w{display:none}
.d .frame{position:relative;flex:1;display:flex;flex-direction:column;border:1px solid rgba(255,255,255,.3)}
.d nav{display:flex;justify-content:space-between;align-items:center;gap:28px;padding:6px 14px;border-bottom:1px solid rgba(255,255,255,.3)}
.d nav div{flex:1;display:flex;justify-content:space-between;gap:16px}
.d nav .mono{flex:none;justify-content:center;width:54px;height:54px;margin:4px 0;font-family:'Pinyon Script',cursive;font-size:36px;line-height:1;letter-spacing:0;text-transform:none;border:1px solid rgba(255,255,255,.55);border-radius:50%;outline:1px solid rgba(255,255,255,.22);outline-offset:3px}
.d nav .mono span+span{margin:12px 0 0 -8px}
.d .date{display:flex;justify-content:center;padding:8px 14px;font-size:11px;letter-spacing:.16em;text-transform:uppercase;border-bottom:3px double rgba(255,255,255,.45)}
.d .mast{margin:auto 0 0;padding:0 10px 14px}
.d .mast svg{display:block;width:100%;overflow:visible;fill:#f4f3ef;font:500 100px 'Bodoni Moda',serif}
.d .mast .a{height:44cqw}
.d .mast .b{height:19cqw;margin-top:3cqw}
.d .foot{display:grid;border-top:3px double rgba(255,255,255,.45)}
.d .foot span{padding:12px 14px;font-size:13px;border-bottom:1px solid rgba(255,255,255,.22);border-right:1px solid rgba(255,255,255,.22)}

/* Sections and their headings */
.d .s{position:relative;isolation:isolate;max-width:1180px;margin:0 auto;padding:40px 16px}
.d .s p{margin:0 8px 8px}
.d .hd{display:flex;justify-content:space-between;align-items:flex-end;flex-wrap:wrap;gap:8px;padding:14px 4px;margin-bottom:22px;border-top:3px double rgba(255,255,255,.45);border-bottom:1px solid rgba(255,255,255,.25)}
.d .hd h2{margin:0}
.d .hd span{font-size:11px;letter-spacing:.2em;text-transform:uppercase}
.d .two{display:grid;gap:18px;margin-top:18px}

/* Glass card */
.d .g{position:relative;overflow:hidden;height:100%;padding:10px;border-radius:18px;border:1px solid rgba(255,255,255,.2);background:linear-gradient(160deg,rgba(255,255,255,.1),rgba(255,255,255,.01) 40%,rgba(255,255,255,.06));-webkit-backdrop-filter:blur(2px) saturate(180%) brightness(1.2);backdrop-filter:blur(2px) saturate(180%) brightness(1.2);box-shadow:inset 0 1px 1px rgba(255,255,255,.75),inset 0 -1px 1px rgba(255,255,255,.3),inset 0 0 34px rgba(255,255,255,.07),0 30px 60px rgba(0,0,0,.6);transition:transform .5s cubic-bezier(.3,2,.5,1),border-color .3s}
.d .g:after{content:"";position:absolute;inset:0;pointer-events:none;background:linear-gradient(112deg,transparent 30%,rgba(255,255,255,.2) 42%,transparent 43%,transparent 47%,rgba(255,255,255,.08) 56%,transparent 66%);background-size:250% 100%;background-position:85% 0;transition:background-position .9s}
.d .g:hover,.d .g:active{transform:translateY(-12px);border-color:rgba(255,255,255,.55)}
.d .g:hover:after,.d .g:active:after{background-position:10% 0}

/* Photos */
.d .lead,.d .shots img,.d .pano,.d .trio img{display:block;width:100%;object-fit:cover;border-radius:10px;transition:transform .4s cubic-bezier(.3,2,.5,1),filter .3s}
.d .lead,.d .shots img{aspect-ratio:16/9;filter:brightness(1.15)}
.d .shots{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin-top:8px}
.d .shots img:hover{transform:translateY(-6px);filter:brightness(1.4)}
.d .pano,.d .trio img{filter:brightness(.95)}
.d .pano{aspect-ratio:2576/944}
.d .pano.wide{aspect-ratio:16/9}
.d .trio{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin-top:8px}
.d .trio img{aspect-ratio:3/4}
.d .pano:hover,.d .trio img:hover{transform:translateY(-6px);filter:brightness(1.2)}

/* About and contact */
.d .pt{display:block;width:100%;height:auto;margin-top:-20px;mix-blend-mode:lighten;filter:brightness(1.3)}
.d #about p{font-size:16px;margin-bottom:14px}
.d .bc{position:absolute;z-index:-1;top:50%;left:0;right:0;width:100%;max-width:640px;height:auto;margin:auto;transform:translateY(-50%);pointer-events:none;filter:grayscale(1) brightness(.45) contrast(1.1);-webkit-mask-image:radial-gradient(closest-side,#000 60%,transparent);mask-image:radial-gradient(closest-side,#000 60%,transparent)}
.d .ask{padding:30px 20px;text-align:center}
.d .ways{display:flex;flex-wrap:wrap;justify-content:center;gap:12px;margin-top:16px}
.d .ways a{padding:0 22px;border:1px solid rgba(255,255,255,.4);border-radius:99px;background:rgba(0,0,0,.35);transition:background .3s,transform .4s cubic-bezier(.3,2,.5,1)}
.d .ways a:hover{background:rgba(255,255,255,.16);transform:translateY(-5px)}
.d .ways a.mail{text-transform:none;letter-spacing:.04em;font-size:13px}

/* Computer width (800px and up) */
@container (min-width:800px){
.d .hero{min-height:1230px}
.d .art.m{display:none}
.d .art.w{display:block}
.d .mast .a{height:24cqw}
.d .mast .b{height:12cqw;margin-top:2cqw}
.d .foot{grid-template-columns:repeat(3,minmax(0,1fr))}
.d .s{max-width:none;padding:40px 14px}
.d h2{font-size:7cqw}
.d h3{font-size:40px}
.d .shots{grid-template-columns:repeat(3,minmax(0,1fr))}
.d .shots,.d .trio{gap:10px;margin-top:10px}
.d #about{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));column-gap:18px}
.d #about .hd{grid-column:1/-1}
.d #about .two{margin:0;align-self:center}
.d #about p{font-size:20px}
.d .bc{left:auto;right:30px;margin:0;width:640px}
}

/* Cards rise in as you scroll */
.d .in{animation:up .9s cubic-bezier(.2,.8,.2,1) backwards}
@keyframes up{from{opacity:0;transform:translateY(70px) scale(.96)}}
@media (prefers-reduced-motion:reduce){.d *,.d *:before,.d *:after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="d" id="top">
<header class="hero">
<img class="art m" src="images/camera-drawing-phone.png" alt="Hand-drawn diagram of a phone camera taken apart, with its parts labeled">
<img class="art w" src="images/camera-drawing-wide.png" alt="Hand-drawn diagram of a phone camera taken apart, with its parts labeled">
<div class="frame">
<nav><a class="mono" href="#top" aria-label="AB, back to top"><span>A</span><span>B</span></a>
<div><a href="#work">Work</a><a href="#about">About</a><a href="#contact">Contact</a></div></nav>
<div class="date"><span>Vol. I, No. 1</span></div>
<h1 class="mast" aria-label="Adyn Bobrowsky">
<svg class="a" viewBox="0 -74 290 76" preserveAspectRatio="none" aria-hidden="true"><text textLength="290" lengthAdjust="spacingAndGlyphs">ADYN</text></svg>
<svg class="b" viewBox="0 -74 670 76" preserveAspectRatio="none" aria-hidden="true"><text textLength="670" lengthAdjust="spacingAndGlyphs">BOBROWSKY</text></svg></h1>
<div class="foot"><span>Videographer</span><span>Real moments, filmed with care.</span><span>Scroll for the work ↓</span></div></div>
</header>
<section class="s" id="work">
<div class="hd">
<h2>The work so far</h2><span>Section A</span></div>
<div class="r">
<div class="g">
<img class="lead" src="images/wedding-cake.jpg" alt="Will and Sommer cutting their wedding cake">
<div class="shots">
<img src="images/wedding-mirror.jpg" alt="The bride smiling into a hand mirror">
<img src="images/wedding-card.jpg" alt="A card reading The Josephs among flowers">
<img src="images/wedding-bridesmaids.jpg" alt="The bride laughing with her bridesmaids">
<img src="images/wedding-seated.jpg" alt="The couple seated during the celebration">
<img src="images/wedding-party-stairs.jpg" alt="The couple with their wedding party by the stairs">
<img src="images/wedding-laughing.jpg" alt="The couple laughing together at the reception"></div>
<h3>Will &amp; Sommer</h3>
<p>The Josephs · from getting ready to cutting the cake.</p></div></div>
<div class="two">
<div class="r">
<div class="g">
<img class="pano" src="images/newyork-street.jpg" alt="A long New York street lined with brick buildings">
<div class="trio">
<img src="images/newyork-arch.jpg" alt="Washington Square Arch in winter">
<img src="images/newyork-saks.jpg" alt="The lit Saks sign at night">
<img src="images/newyork-vessel.jpg" alt="Stacked staircases of the Vessel"></div>
<h3>New York</h3>
<p>Streets, lights and architecture around the city.</p></div></div>
<div class="r">
<div class="g">
<img class="pano wide" src="images/disney-tower.jpg" alt="The Hollywood Tower Hotel lit up under a full moon">
<div class="trio">
<img src="images/disney-castle.jpg" alt="Cinderella Castle above the crowd">
<img src="images/disney-station.jpg" alt="The railroad station clock tower">
<img src="images/disney-spaceship-earth.jpg" alt="Spaceship Earth glowing green at night"></div>
<h3>Disney</h3>
<p>Personal work from the parks, day and night.</p></div></div></div>
</section>
<section class="s" id="about">
<div class="hd">
<h2>The movie<br>in my head</h2><span>Section B</span></div>
<img class="pt" src="images/adyn-portrait.jpg" alt="Black and white portrait of Adyn smiling, chin resting on his hands">
<div class="two">
<div class="r">
<div class="g">
<h3>About me</h3>
<p>For as long as I can remember, I’ve always loved making movies in my head. I play out everything before it exists: the lighting, the angle, the music.</p>
<p>Taking that vision, the one trapped in my head, and slowly releasing it shot by shot until it’s brought into the world.</p>
<p>That’s what I want to do with your story. Picture it, film it and hand it back to you the way it felt.</p></div></div></div>
</section>
<section class="s" id="contact">
<img class="bc" src="images/contact-phone-camera.jpg" alt="">
<div class="r">
<div class="g ask">
<h2>Have a memory<br>to capture?</h2>
<p>Tell me about it.</p>
<div class="ways"><a class="mail" href="mailto:abobrowskybvs@gmail.com" target="_blank" rel="noopener">abobrowskybvs@gmail.com</a><a href="https://wa.me/19544220323" target="_blank" rel="noopener">WhatsApp 954-422-0323</a></div></div></div>
</section>
</div>
<script>
const io = new IntersectionObserver(es => es.forEach(e => {
  if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); }
}));
document.querySelectorAll('.r').forEach(n => io.observe(n));
</script>
</body>
</html>
```
