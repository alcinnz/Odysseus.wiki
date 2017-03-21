The goal here is to help users revisit pages they forgot to bookmark, for which I'll use three techniques which are all fairly common to modern browsers (though I'll take my own/elementary spin on it).

## History page

Accessible from the appmenu and the "New Tab Page" (see later on this page), this would be designed for easy skimmability. It will be presented like a simple list puncuated by date headings. For the skimmability changes in the dates (within the headings) and the times (within the list items). 

To improve skimmability while scrolling, the date you've scrolled to will be shown near the scrollbar. Similarly for recent history items a screenshot will be displayed in the same space as the date when hovering over it. 

While on this page the addressbar will double as a history searchbox. When being used as such it supports tokens for domains, keywords, and tags (for which SKOS inference would be useful). These same tokens would be shown as options in a sidebar resembling the bookmark's. 

## History Autocompletion

Pages you've visited before will be fed into the autocompletion.

## Top Sites

When you open a new tab you probably want to go someplace. As such I'll render your most visited (and pinned) pages into a centered grid in that new tab. 

Furthermore if I need to [get you started](https://elementary.io/docs/human-interface-guidelines#welcome-screen), I'll place some (unpaid for) suggestions in place of places you've visited. 

Hovering over an item will give you controls to keep it on the screen or never show it again. Additionally users will be able to rearrange pinned pages using the left & right arrow keys or [drag & drop](https://github.com/RubaXa/Sortable/blob/master/Sortable.js). 