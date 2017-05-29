The goal here is to help users revisit pages they forgot to bookmark, for which I'll use three techniques which are all fairly common to modern browsers (though I'll take my own/elementary spin on it).

## History page

Accessible from the appmenu and the "New Tab Page" (see later on this page), this would be designed for easy skimmability. This skimmability both acknowledge that people rarely read webpages but rather skim them, and should make it faster to find the link you're looking for. It will be presented like a simple list puncuated by date headings. For the skimmability changes in the dates (within the headings) and the times (within the list items) would be bolded. 

To improve skimmability further while scrolling, the date you've scrolled to will be shown near the scrollbar. Similarly for recent history items a screenshot will be displayed in the same space as the date when hovering over it. 

While on this page the addressbar will double as a history searchbox. When being used as such it supports tokens for domains, keywords, and tags (for which SKOS inference would be useful). These same tokens would be shown as options in a sidebar resembling the bookmark's. 

Visits to internal pages should not be included in the browser history. 

### Depicting navigation history

A major component of browser history lost in most browsers is the navigation history between pages. Preserving this could lend context that helps locate the appropriate history item even quicker. 

Visually this would be depicted as colorful lines behind the history items attempt to fill the full width of the viewport. Crucially this depiction should be as inconspicuous as a background texture on any other webpage. ![The sort of look I'm going for. ](http://cdn.londonandpartners.com/images/explorer-map/tubemap-2012-12.png)

Specifically I'd depict each tab as a different hue, and reuse the hues for tabs which were never open at the same time. The hues for the depicted trees and the positions for each branch would be allocated by subdividing the color spectrum and canvas width into however many sections as I need. The subdivision would be done by starting off with the most recent page being allocated the position in the center of the spectrum, then whenever I need more colors/positions opening up the center of the gaps. The color spectrum being cyclical would give me an initial two positions whereas the screen being linear would give me the edges and the center. 

Interactively hovering over a link should brighten and bolden the navigation lines to/from that link, and clicking one should navigate to the other end of that line segment.

For users utilizing accessibility technology (A.K.A. Orca) I can use an even simpler technique: [aria-flowto](https://www.w3.org/TR/wai-aria/states_and_properties#aria-flowto). 

## History Autocompletion

Pages you've visited before will be fed into the autocompletion.

## Top Sites

When you open a new tab you probably want to go someplace. As such I'll render your most visited (and pinned) pages into a centered grid in that new tab, as there's a high probability you want to go to one of them. However a link to history would be provided in case you want to revisit some other page, and the addressbar should cover all other bases. 

Furthermore if I need to [get you started](https://elementary.io/docs/human-interface-guidelines#welcome-screen), I'll place some (unpaid for) suggestions in place of places you've visited. 

Hovering over an item will give you controls to keep it on the screen or never show it again. Additionally users will be able to rearrange pinned pages using the left & right arrow keys or [drag & drop](https://github.com/RubaXa/Sortable/blob/master/Sortable.js). 

### Implementation notes

With SQL it should be trivial to query the top visited, pinned, and recommended sites. However the trick with the recommended sites is to gather the metadata and distribute it with the app. 

PhantomJS [can prove handy](http://phantomjs.org/screen-capture.html) here, given we can hand it a curated list of recommended websites. Placing that list on a website (say this wiki) should make it easy for PhantomJS to access and for me to accept and curate suggestions. Since PhantomJS supports Node.js modules (though that may be buggy), I could use the same modules as elementary.io to compress the screenshots and another module to write the data out to SQLite. (If these modules don't work I can wrap the binary commands myself)

Once I have the recommendations in a SQLite database I can ATTACH it to the main database to combine it with the other SQLite queries.