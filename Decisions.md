## 2014: On Selecting Durandal and Mimosa

(You can safely skip this section to get to the nuts and bolts)

The web framework I've chosen is Rob Eisenberg's [Durandal](http://durandaljs.com/), which I picked after going through Yeoman's [list of generators](http://yeoman.io/generators/). Yeoman is a build tool for web applications that I was evaluating as I was learning how modern web development worked. Durandal isn't actually listed in that list of frameworks, but as I googled each one I happened to read a comment about how .NET programmers might like Durandal, and upon reviewing it I realized that this was exactly what I wanted: cleanly architected, opinionated about good development practice, and supportive on modular Javascript techniques. The selection of DurandalJS also happened to lead me to David Bashford's [MimosaJS][mimosa] build tool, which promptly replaced [Yeoman][yeoman] because I liked its documentation better.

One of the principles I have is to use tools that are "universal and ubiqitous" , so why didn't I stick with a hugely popular framework like Angular or Ember? I just didn't like the way that they were unopinionated about good development practice, yet forced you to do tasks "their way". They struck me as frameworks that weren't developed with clear architectural concepts in mind---at least, I could tell from the documentation and tutorials available at the time. Instead, they implement specific solutions to common problems without committing to a specific approach to web application code design. For experience web app developers, that might be useful, but I am starting from scratch and WANT to have some good scaffolding in place. I also have no patience or ability to remember arbitrary conventions, so Durandal provided a better fit by providing detailed documentation for a workable shell that I could learn from. 

On a side note, the Angular team later hired Robert Eisenberg to help make their 2.0 version, so my selection of an off-brand framework is perhaps more visionary in that light ;-)

## 2016: On Selecting Gulp and Durandal

I've switched to [Gulp](http://gulpjs.com) from Mimosa because it seemed easier to write extensions with it. The idea of 'code as configuration' was very appealing, and very Javascript-y. 

Of interest: Rob Eisenberg left the Angular team after several months and started a new framework that supercedes Durandal. It's called [Aurelia](http://aurelia.io/). I haven't looked at it, but I'm very curious to see what he's done to approach what he considers his ideal framework!