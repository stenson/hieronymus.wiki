A brief & surely incomplete guide to the bizarre & ill-advised, highly _ad-hoc_ Markdown dialect employed by “Hieronymus” (the Markdown parsing tool developed for [Tonal, the Goodhertz blog](http://tonal.goodhertz.co), and named for St. Jerome, he of the many biblical glosses, and Hieronymus Bosch, because — like his paintings — this dialect is full of weird characters.)

### Differences from Markdown

Shouldn't be many. All the standard stuff is supported, `_italics_` & `__bold__` (or `*italics*` & `**bold**`), and `[links](http://example.com)`, etc. And if it isn't supported, it should be. Unless it's an image. Got special syntax below for all rich media as an expanded set.

### Special Stuff

__N.B.__ Hieronymus employs lots of "option+" keyboard shortcuts to reach for characters outside the domain of most written language.

- ___Figures___ — ƒ _(option+f)_. This is for wrapping all rich media in break-out “figures.” Use this in combination with the following syntax ƒ«($media-type):($src)». For example, to include a fourloops figure, `ƒ«iframe://fourloops.goodhertz.co/statics/into-the-sea.html» (§:callout)`. $src is a relative or absolute path to  a media src, and $media is one of:
    - image
    - iframe
    - audio
- ___Class Annotations___ — § _(option+6)_
- ___Dropcap___ — ∂ _(option+d)_ Put this immediately before the letter you want to dropcap, i.e. `∂We the people` will end up with a dropcap `W`