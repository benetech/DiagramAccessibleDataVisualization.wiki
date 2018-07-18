# CSUN 2018 Charts Accessibility discussion notes

## Participants:
Jeff Witt, Charles LaPierre, Doug Schepers, Øystein Moseng, Vidar Brekke 

## Discussion:
Separation of data from presentation

I think the group agreed that there should be a way for user agents (think browser extension or screen reader) to access a data set with essential / core semantics intact, so that the user may interact with the data in ways the page author may not have thought of.

Different ways of presenting data were discussed. 
* JSON query
* GraphQL query
* XML doc type
* HTML table or ARIA equivalent

Some of these methods require a lot more effort on the part of developers than others.  Given that some data sets are pretty small / low complexity, a single standard doesn’t seem to make sense. Perhaps a choice of 2 or 3 would work?

I think we agreed that for some small data sets, a table (in the HTML semantics sense) presentation may be simplest to implement. It is particularly feasible in terms of ease of implementation, given the fact that the table may frequently be visible with the chart or offered as a toggled Chart/Table view option.

GraphQL was discussed as a potentially flexible solution for larger data sets, in that it is designed to allow you to request any portion of a data set, with considerable flexibility.  Open question is how robust and easy to implement is GraphQL?  How much development overhead to implement?  Are all needed semantics included?

I expressed my personal desire to, as much as is feasible, establish common semantics and UI conventions for charts, with the primary goal being to have a common baseline experience for the types of charts that we encounter most frequently in day to day web reading.  I'm specifically thinking of bar, line (single and multi-series) and scatter plots. Some implementations of tree semantics, like stock market sector heat maps, or nested donut charts, may also be included. I'm of the opinion that people need to have robust access to these common chart types in order to be an engaged citizen in civic / political discussions. 

However, I'm clear on the fact that there are a growing number of of chart and infovis implementations where an optimal UI may be difficult to discern, or where there may not be much UI overlap with the most common chart types. For this group of visualizations, my questions are: what are the common semantics and how should they be expressed for minimal accessibility. It may well be that minimal accessibility in this domain doesn't actually achieve robust usability, but still I think that's the appropriate goal at this stage -- define common semantics and conventions for expressing them.

Standard UI considerations

There should be a common way to learn about what controls are present in an infovis. Maybe these should be part of the Description? Maybe the UI or infovis structure overview should be separate from the Description, which may be more likely to be used to describe the character of or key findings in the data?


	- grid navigation
	I'm inclined to see grid navigation, where the user uses up, down, left, right arrow keys to move from one data point to another in a series, and from one series to another, as very common. I suggest that mapping be considered standard lowest-common-denominator keyboard UI when feasible.
		-- same orientation
		I suggest the grid have the same orientation as the table, if a table is also visible.
		- what is spoken?  what is focusable
		(axes, other data may be separate tab stops)
		-- Generally, I think it would be good to give user control over reviewing single vs. multiple series at a time.  Content authors may default to one or the other depending on data type, but having the flexibility to switch review modes sometimes helps.
		- I will note her (though I don't think we discussed it) that the optimal info output order for speech may vary depending on how quickly you're navigating in grid UI.  If you're looking for a particular value in a stack, or wanting to "skim" quickly, then "data, new-header, same-header" is optimal. The default for table navigation is usually "new-header, same-header, data".  I'm tempted to make it speed-sensitive, but we know there are separate issues with that kind of UI.

		-- synchronizing visual highlighting in table rows and the associated data series (or points as appropriate) seems sensible to me, but I don't know what weight to give that recommendation.

	- keyboard access to tooltips
	It's fairly standard to pop anything that appears on hover, also on focus. This works well as long as there are no interactive elements in the tooltip later, in which case it is more semantically a dialog.  Grabbing focus for dialogs if they pop on focus instead of on click of Enter keypress means rapidly moving through a series or between series with arrow keys becomes problematic.

	- ability to make tooltips sticky
	For a few different scenarios, it would be good to have the ability to make tooltip/callout layers sticky.
		- pan over them with mouse
		Magnifier users may have difficulty reading tooltips, when the tooltip layer moves or disappears when you move the mouse.  Magnifier users may want to move the mouse over the text in the layer, to read it (possibly with speech output)
		- print them
		In some cases, it would be useful to include callouts or tooltips in printed material.
		It's worth noting that callout may be structurally distinct from on-hover or on-click layers. Having multiple callouts present at one time (particularly to contrast different data points) may be a common scenario. With callouts I'm assuming the author intended to call attention to a particular data point or set of points. With tooltips I'm assuming the author was making the info available on demand.  But it may make sense to use similar keyboard UI conventions for both types of layers.


	- data selection from dense/multiple series.  My key point is that selection of a point in a series, or a series among multiple series, can effectively increase contrast. This is particularly useful when you have a crowded color palette, or dense display with overlapping lines or segments.
		Example visual treatments on selection:
		- make line thicker
		- make border thicker
		- make background of 2D segment darker or lighter
		- animation (shimmer?) treatment
		- change color
		- change line style

	- in some cases, highlighting (as on hover) may be distinct from selection (as on click). Semantically, I prefer treatment where the change in display is similar/overlapping. Example: on hover, a line gets thicker. On select, the line gets thicker in the same way, but also the ther series not selected are tinted grey.

		- 3-state selection (shaded, grey) -- on, background, removed
		I'm of the opinion that having robust data selection UI is of such high utility that it should be virtually everywhere. So, I'm an advocate for what I call 3-toggle-state selection.
			1) on (normal styling)
			2) background / deemphasize
			3) removed.  In some cases, backgrounding doesn't help with analysis. This is particulary true if one data series dramatically changes axes. A related issue is that removing series and the resulting re-scaling of the ON and Background data may move points of interest in such a way that the thing you were wanting to pay attention to is now lost.

			Just to clarify, with this scheme, highlighting may be considered a 4th state and a 3rd visual treatment.

		- not terribly discoverable
		We discussed that while this 3-state toggle thing is available with several charting packages, it isn't terribly discoverable. One common toggle method is click on items in the chart legend, but they frequently don't appear to be active UI elements, and styling them as such may diminish the visual appeal. Some chart packages also allow state change of series on click, but this is similarly not very discoverable (though perhaps better than the legend items).



	- pinch-zoom should work on the whole chart
		Pinch-zoom is problematic with charts because it is layered with pinch-zoom of the surrounding page layer. Low-vision people make frequent use of pinch-zoom, but can find themselves trapped in a chart if both are active at the same time.
		A second problem with pinch-zoom is that rescaling of axes (imagine if only the X dimension of a stock price chart is zoomable) can make interesting data point jump away from the center of the pinch. They can jump entirely out of view if you are zoomed into the page first.

	- common UI for Maximize?
		I wonder if there should be a common way to say "let's use the whole screen". If so this might be one way to bypass the 2-active-layers zooming issue.

	- use buttons or voice commands to change displayed range
	I assume that core voice commands may have a key benefit in allowing blind users to keep their hands on a tactile feedback-based UI (think "scrubbing" with vibrotactile or audio feedback on a touchscreen surface).

	- we should work on a set of standard voice commands that could be applied across data types (and chart types?)
	Everyone agreed that it would be good to have a core set of voice commands for data analysis. We should brainstorm a list.  Fidelity implemented 4 or 5 commands as a hackathon project and it worked well.

	- voice commands could enable easier digging through a set of data points that are stacked/occluded visually.  Hover the mouse somewhere, and it could say "8 points in this region, ..." and read the relevant columns etc. Then a voice input command could select from the list.

	- hover selection for small data segments -- how to handle?
	How should people interact with data segments that are of negligible size? In some bar charts there is a minimum of 1px displayed, but it is not consistent.  Having that ability to toggle between calling out a single point (segment) vs. series (stacked segments/ bars) might help access these sliver data segments but I don't know how discoverable that would be.

	- ability to switch color palettes? I'm not sure if this is feasible, but a Dark Mode has real utility to a lot of low-vision users (as well as being preferred by many mainstream users)
		- ability to switch to line/dotted/dashed as a palette choice would help with some color vision anomalies, as well as with output for tactile graphic UI.

	- Related: several big chart publishers (Financial Times, Bloomberg, etc.) uses tinted background with good mainstream usability. Grey, buff/yellow, pink, blue are common.  Some low-vision users also appreciate tinted backgrounds. I'd like to get data on what background tint saturation is optimal, across commonly used hues.  Occasionally I've seen charts where the background seems overly dark or overly saturated but it's rare.

	- speaking of shading, some chart types (I'm thinking of probability cones for options charts, or confidence intervals) have paired data points or series.
		How do we connect them structurally?
		Do we have anything to say about best practices for visual treatments?

	- similarly, in some charts a line/series may be semantically connected to another series (dots).  I'm thinking of regression and moving average lines. How should they be connected structurally if the interaction defaults mentioned above make sense?  Do we need a notion of "peer" data points within different series, or peer series?

	- for some charts, I've seen examples where instead of overlapping lots of series of data, they'll have side-by-side separate charts with a shared Y axis.  In this example I wonder if peered highlighting and /or selection might be beneficial for contrasting points between the series.

	- I suspect a limit of 3-line styles (solid, dotted, dashed) is a practical limit for usability in default state.

	As a research proposition, I think it should be possible to recommend standard line widths, do sizes, gridline sizes, axis text styling, axis tick mark sizing, and contrast ratios for data points.  I have some hunches for these but I don't have strong data to back them up.  What I'd really like to do next is a series of usability studies, with separate mainstream, low-vision, and blind user groups, and find optimums for each.

	- what do we know about optimal between-segment (for stacked bars) and between-line (for multi-line) contrast?  Are they the same between types? I suspect slightly lower contrast with segments may be as usable vs. lines. Does the minimum contrast change in dark mode?

	- Optimal annotation or point-label or segment-label text size?

	- what can we say about optimal ways of highlighting segments in a series (I'm thinking about recession period tinting in government debt or stock market index charts)

	- I'm of the opinion that data point markers are seldom beneficial in multi-series line charts, but I wonder if it might be included as a toggleable option, as they could sometimes help with output for tactile / 2.5D printers.

	- Does it make sense to include sonification (tone pitch mapped to Y axis value) for line charts?  Does it make sense to have a standard sweep command, to get a quick overview? If so, do we need a UI for speed control of the sweep?

	- Similarly, is it feasible to use the web vibration API to enable scrubbing with touchscreen displays?  Super-easy to implement.

We discussed tooltip on hover behavior and some of the problems that some users encounter
	- the tips bounce around a lot with the date. Can this be dampened?
	- The tips (to me) frequently appear to be too close to the relevant data point
	- the top layer is frequently overlapping surrounding data with would have been useful to consider in context.
	- The tips may be locked into the SVG frame, which compounds the overlapping-useful-data problem
	- counter-argument is that HTML tooltips may bump into or extend off of the drawing viewport for a page.
	- Tips may flip back and forth between left-of-data-point orientation and right-orientation, which is hard or just annoying to track visually sometimes. This is much more difficult for magnifier users.

	We should say something about use of timeouts for dwell duration for tooltip layers, if we're discussing UI for toggling stickiness.

Narrative nature of summaries
We discussed the nature of data visualization and common elements of the author's intent.

We discussed the notion of "getting the gist of it" with a chart summary. This idea comes up a lot in terms of goals for easy review of charts. It makes sense conceptually as a natural extension of ALT attributes for static images. "Just tell me what I need to know" is a reasonable proposition.

Personally, I'm resistant to the seductive overuse of this concept because I believe...
1) Easy summarization depends on the character of the data. Sometimes data summarizes easily, sometimes it doesn't.  Tools should not make assumptions for the user about the richness or lack thereof in a set of data.
2) The tasks and questions that a user has for a given set of data may vary greatly from one user to another.
3) Even if we make summarization an option for infovis authors, there is potential for mismatch between what the author though was conveyed (tasks or questions again) and what the user thought.  
Pushing infovis authors toward a requirement for making judgment calls here is in my opinion really dangerous. We should strive to the fullest extent possible to enable infovis consumers to richly interact with data and draw their own conclusions or generalizations.
This doesn't mean that we should in any way de-emphasize callouts or annotations if the author provides them. Indeed they may be the most important elements in the infovis when present, most of the time.

In my opinion, this concept is central to robustness in datavis UX:  *TASKS* AND *QUESTIONS* FOR ANY GIVEN SET OF DATA ARE OF THE ESSENCE.  We want to enable easy, flexible, robust access to tasks and questions.  There may be mutiple sensible mappings for a set of data. The optimal mapping and interaction UI may vary considerably from one task or question to the next.

Maybe we (I) should add FINDINGS or MESSAGES to TASKS and QUESTIONS?  I need to ponder that.

Another thing we discussed is story-telling and how that overlaps with the intended messages in a datvis. 
- Some chart authors have a particular item or range of items that they want to call out. With these they may have opinions about a sensible order for the items to be read out / considered.  Some infovis are explicitly narrative. 

Some are narrative and involve animations.  I assume that the usual options for control over animation apply, but maybe we need to consider different defaults with regard to pause state between landmarks in an animation?  Authors should not make users fight the timing/pacing of a narrative visualization.

We discussed how a series of annotations or sticky tooltips on a chart is structurally somewhat analogous to a Guided Tour walkthrough that is an increasingly common UI pattern for introducing users to new or changed user interfaces. See joyride.js, etc. (around 15 packages commonly available).  I pointed out that to my knowledge there are no really accessible guided tour JavaScript packages, but that standardization of keyboard UI shouldn't be difficult. Perhaps it would make sense to use the same UI conventions for chart annotations.  It occurs to me now that the (sometimes subtle?) distinction between author callouts and sticky tooltip/info layers may be important in this standard story-navigation UI. (akin to alert dialog vs. alert vs. dialog?)

Printing

I think it's worth considering that a few of the above-mentioned conventions, combined with simple print output filters, may enable a collection common and affordable accessible interaction modalities that may cover essential needs in many of the core chart types.
- filters
	I think it would be good to have a common Print Black & White output option.
