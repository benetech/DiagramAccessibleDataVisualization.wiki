# Data visualization Task Force Meeting
9/11/2017

# Participants: 
Charles LaPierre, Ted Gies, George Kerscher, Doug Schepers, Jason White, Rachel Comerford, John Gardner, Mario Konecki and Amaya Webster

# Regrets
Bruce Walker, Steve Noble, Gregorio Pellegrino, Øystein Moseng, Vidar Brekke

# Action Items:
* Doug will remind the group to email the list with who they are, what their interest in the group is and what they hope the group will accomplish this year 
* Doug and Charles will set up the problem space and current solutions table
* George, Charles and Amaya will amend the Standards WG charter to include the data visualization deliverables
* Ted will send the group the bibliographic information of the author he mentioned during the call. “E. Tuffty”
* Ted will prep some background information and context on the work he did with Highscharts to share with the group during our next call
* Doug will provide the group with a summary of what the W3C is doing in the data visualization space
* Charles will follow up with Ed Summers about joining the group

# Discussion:

Charles: Welcome to our first meeting. There are a few regrets. The folks from Highcharts couldn’t make it, Steve Noble, Gregorio Pellegrino, Christina Mussinelli and Bruce Walker also couldn’t make it. Doug, why don’t you lead us off and sort of explain what’s going on. 

Doug: I think we all know each other and if we don’t we can make ourselves known over the course. I think if each person sends an email for the sake of time saying what their affiliations are and what their interests in this task force are and what they would like to accomplish. I will take the initiative to remind everyone to do so. I also think that part of that is thinking about who else should be involved. If they are already part of DIAGRAM or if we wish they would be, specifically in regards to this task force. And with that, I will kick off the goals that we see are. George Kerscher said it best at the last DIAGRAM meeting. The focus of accessible data visualization must be a digital first, or accessible first approach to presenting the data. Once we have that, there are all sorts of other things we can build on top of that with. I’d also like to connect us with the interactives folks, because there is a lot of interactivity around data visualization. So, given that, what we want to do is find a standardized way of representing way of representing raw data within visualizations, I think we will best be able to accomplish focusing narrowly on how to accomplish that and more broadly on applications that can be built on topo of that such as sonification, tactiles, when you transport the data natively, born accessible, born digital. Let’s focus on two areas, what’s the best way to embed and transport the data, and two, where are the applications that we will use the data, and I think each will inform the other. We might find we need more data than expected. And so that’ my focus, if anyone has any suggestions on what is missing, or something to enhance, or want to push back, please do so now.

Charles: I have a question, in the first part, how to transport and embed the data, I’m trying to figure out what you mean by that. I was thinking you would have tagging or something to the data that we could then, like the Diagrammar, add on to different things, like an attribute.

Doug: that is what I mean. There is a number of mediums through which we can transport data, we might have SVG graphic, which are XML and have ARIA attributes, so therefore they are a natural mechanism to attach that data, but we still want to have a schema, an ordered way that we want to attach the data so it can be easily consumed. And there might be circumstances where we are transporting video, or gifs, or rashers of some sort, because of the needs of the system, so we might want to look at metadata ways of transporting data, not just through vectors, but also through metadata. So, we want to make it generalizable. It’s how do we package it and embed it so it can be sent over the wire. 

Jason: A consideration there is if you have data and a visualization of it, then there is a question about you want to transport the data is someway so it can be made accessible, and if you want to also carry information about the visual representation. I dent mean everything about it. Just some aspects that might be useful when someone who is using a different representation that’s made accessible is looking at someone using the visual representation, there might be information we might want to carry over that goes beyond the actual data. I’m not trying to make a decision right now, but I think we’ll have to determine that during the course of this. And we’ll probably want to keep those distinct. 

Doug: To summarize, he and I have lots of conversations about this. If I’m blind and I’m talking to someone looking at the bar chart, I might want to be able to say the “red bar” and not the longer detailed label, so I would need the information that the bar is red. 

Jason: Or even you actually want to produce a tactile graphic of it so you’re working from the original visualization as a starting point. I’m not saying one way or the other, there are just things to think about.

George: In my view, the simplest example, using the bar chart, might have been generated form an Excel spreadsheet and traditionally the publisher takes that generated image and slaps it into the publication. But what we want to do is also provide standardized ways of providing the data and generating that visualization, that allows us to get down into the data. And then the visual features that allow the blind person to discuss the visualization you need that too.  A part from that simple example, we need to be able to support that, but then you get into big data stuff. Where the data is so huge that examining… you’re not looking at a 5x5 Excel table, you’re looking at thousands of entries, so way of taking the visualization of the data and translating that visualization into mechanisms that are more digestible for the blind person is absolutely essential. Because this visualization is generated with DAISY we have opportunities to make it accessible if we can translate the visualization into more than vision but into a base data set that can be consumed like that simple pie chart could be. 

Doug: George, you made me think of two points. Once, data visualization isn’t the full story on the data. It is a view into the data. It might be aggregated or it might be summarized or subsets in some way, so we need to be able to have an easy way to get at the full data set. And the second thing, especially actionable for us, maybe what we should be having is a task force or a group that does best practices for data visualization in general and accessible data visualization specifically. 

George: the drill down methodology

Doug: and the interactivity as well. Does anyone else have any thoughts on scoping out the problem space?

Ted: I do. I think that there is something to be said about the authors reasoning behind selecting a visualization. So, if you talk to the author, they may or may not have carefully selected the vehicle of communication. What was their reasoning behind that? That’s information you wouldn’t get without talking to the creator. That’s maybe an interesting thing to explore. And I keep thinking about separating content from presentation. When you get into visualization it is a means of presentation, whereas CSS is purely presentation, a visualization is presentation plus semantics, so I think you have to think a little about what the extra stuff implied by the visualization. I think I need to reread some of E. Tuffty books. He’s one of the viz leaders. So, there is semantics, there’s content created, if you say the text equivalent is in the source data, I think it goes beyond that. I think it’s like there is a new layer of content that isn’t just presentation. What are the trends depicted?

Doug: Or what are best fit lines? What are clusters? Things like this. 

George: Who are the thought leaders? Providing us with the author and a publication or two. Did he do the periodic table?

Ted: He did visual explanations, visual display of quantitative information, beautiful evidence, he did that. 

Jason: An extra item, this was raised earlier when you mentioned potential data sets with thousands of rows. When it’s visualized and we have corresponding metadata, obviously if it’s a large data set you don’t want to load all the data simultaneously, you would load what corresponds to what’s being visualized, and as the interaction takes place you have to upload the additional data, representation and meta data, so we’ll need practices for doing it and on the how to make it accessible side, I think the most important consideration is how to make it cognitively tractable. It seems to me that the cognitive issues become very significant. So, we need to think about the different approaches that make it cognitively tractable to perform the task and that may vary depending on the nature of the data set and the nature of the task, so having practices associated with that and recommendation on how to do it. 

Doug: That’s great. I’ve let this conversation get deep in the technical weeds, so I’d like to go back to our goals, the goals for this meeting and for the group in general. What is the next thing we need to address in the next twenty minutes?

Charles: Yeah, so what can we accomplish realistically? I’d like to find out how often this group would like to meet. 

Doug: How about once a month initially and then we can decide what regularity we want sub groups to meet if appropriate. 

George: that works.

John: How often we meet depends on what we are trying to accomplish, and right now I’m a little confused on what we would do between now and the next meeting.

Doug: Between now and the next meeting, we want to have a robust email conversation that spells out each contributor’s goals and that sets up a framework that we can discuss at the next meeting.

Jason: I think that’s fair. In addition, has anyone done any analysis of prior art in this area, so we know what solutions have already been tried with what success to both of the problems Doug outlined earlier?

Doug: Ted Gies and Highcharts started with a great one, a basic level of encoding data with aria attributes for example and adding a layer of interactivity on top of that. Ted you were a primary driver of that I believer, do you think it would be useful for a few of us who are already familiar with Highcharts to sort of spec that out, for its merits and advances between now and the next month. 

Ted: yes, thanks a lot for that I’m happy to distribute my materials that support the problem space. Highcharts have folks like linked in that use them. We presented that two years at CSUN. I can send out a PBT that gives background and context. We did some user testing on that and it is a live thing that’s been implemented into the library. I could even talk through the project and sometimes it helps to form a mental model by hearing what you actually did. I could probably do that in ten minutes or less. 

Jason: I was peripherally involved with what has been done in the W3C so that might be useful background for people who aren’t engaged in that area.

Doug: I can give a summary of that. 

George: Did Ed Summers express interest?

Charles: He didn’t. I don’t know if it got lost in the shuffle or if SAS is doing their own thing. But the folks at High Charts were really excited. I can reach out to Ed again if you all think it makes sense. 

George: I think it would be worth it. We want to make sure we don’t inadvertently lose him

Doug: I would like everything we do to be unencumbered by intellectual property because if we start down that path we will complicate the process and potentially hamper ourselves, so I want it to be a generalized solution.

Charles: For the DIAGRAM Center that is a must. So yeah, I’ll try again to see if I can get Ed on board. 

Doug: I think this a great starting point. I will take initiative to send out reminders for us to take to email the concrete goals we want to accomplish by this time next month as well as our interest in the group.  Does anyone disagree with the basic premise of what we are trying to accomplish?

Ted: I think it’s a big problem space and I think you can attack it on a lot of different levels, you can break it down a lot, I think it would be useful to somehow see a dashboard of the problem spaces, the sub topics of accessible visualization and agree on which we will focus on.

Charles: I like that. I think we can attack that one with a shared Google doc. that is something we’ve done in other task forces with developers, so you can add as many columns and rows as needed. 

Doug: that sounds great

Charles: I’ll create this and share with everyone and link to it from our wiki page and we can start brainstorming some of the different thing we want to tackle. 

Mario: Maybe it would be a good idea to use this shared document to create a dashboard of state of the art in this area. Based on that we can tackle the points that are not carved by the existing solution. 

Doug: By finding how it’s been done we can focus on best practices and extend it or add new stuff on top of it. 

Charles: Form that google doc we can link to examples of the art. Even if it’s proprietary we can see how they are doing it and come up with an open source way of doing it.

Jason: quick question, are there any generic data representations for instance using Java Script, or some of the newer metadata formats, that people are using to transport data around for visualization purposes. It’s useful to know about because we might be able to harness it.

Doug: there is also Chart ML which is at least notionally attempting to do this, but I haven’t been able to find a concrete spec for it.

Mario: Because we have this brain storming in the document, we’ve heard so many different angels, so for example another one, would be to make different levels of presentation and comprehension, for example, what’s the purpose? Maybe someone wants general and another one wants to analyze in more detail so those are different levels of presentation. I think the brain storming of existing space and goals and idea, is a great idea. If we do this in the next month we will have a good space of information for our next call.

Doug: Is there anything anyone wants to mention organizationally that you want to task me with before the next month?

Charles: You and I can get the table set u and send out emails to everyone and discuss when the next meeting is. We’ll continue this conversation over email and once we have the basic table, we’ll open it up to everyone and let people to contribute and if they thing we need another table we can create it. So it will be a living document. I’m free to stay as long as anyone else want to talk, but if not I can give you back 15 minutes. 

Jason: I think problem two needs analysis in regards to what the accessibility requirements are. 

Charles: For sure, that’s why we can keep adding more to our table, or set up new tables. Because each one of those visualizations could have its own accessibility issues involved. To find something generally verse going in-depth depends on the data, and we might have to customize this for the various concepts we’re thinking of. 

Jason: Briefly, when I’ve been in prior discussions of this, for instance with the W3C SVG accessibility task force, it became evident that there is a large variety of data visualization techniques that can be used in combinations in quite complex ways, so it would be useful to have for the benefit of any one who isn’t familiar with them in depth, so it would be interesting to know if there is a document somewhere that describes what they are, what the standard conventions for using them are, and catalogues the different types and how they might be used to solve data representation problems. 

George: Our funder, department of Ed. has a focus on K-12. I would hope that we could roll out best practices, or products of our work iteratively and not try to solve everything, especially things that might be used by the publishing industry today, both in K-12 and higher ed. So, focusing on what might be able to be generated from publisher workflows. 

Charles: That’s a good suggestion. 

George: We’ll also have to put this in our charter for the standards work under DIAGRAM

Charles: Yep, we can do that. I thought it might be a developer’s thing, but the more I look at it I think standards make sense. If we come up with solutions it gets into developers, but for now its standards for sure. 

Rachel: NO questions or concerns, I’m still not sure 100% sure what our end deliverable is. 

John: We need to think what we don’t want to do and what we do. I’ve written many articles and my images I’ve been told are better than most, but most are pretty bad. In any case, I’m not sure this is a subject we should get into. I think it may be an unsolvable problem. Best practices, that’s what we need. If we get really good best practices and maybe some suggestions of formats and vehicles for data transfer that would be huge and I hope we concentrate on that. 

Charles: I think for huge data sets, obviously, publishers won’t put them into their eBooks, it’s just not a possibility. And sometimes there are other copy right issues. But sometimes linking to the data may be the only way we can solve that, and not even touch the how you would change the visualization as a whole for complex data structures. 

Jason: What happens if it’s a web application, one of the purposes of which is to provide means to view the data and it’s very large? That’s something a person could encounter in their work or in their studies. I’d be concerned if we developed a solution that worked in a static publication, but not in a dynamic application context. Embedding is going to happen increasingly, I think how you handle it when it’s a web application is the interesting question there. And any approach that’s worth spending time on needs to be able to come up with a solution to that.

John: What do you mean by dynamic?

Jason: It might just be part of a larger set that’s available in an application. How do you handle the navigation around it and the different views of it and making it accessible so your accessibility solution keeps up with what is happening in the application and the visual interface as you’re interacting with it and I think that’s the challenge? My understanding based on the W3C discussions in this area is that there are applications that generate visualizations from data sets and enable the user to move through them and examine them interactively with various control, so that’s what I was referring to You need an accessibility solution that is going to be able to handle that situation.

George: My understanding is that there will be some visualizations presented, but a link out to the actual data and an interface that allows the examination of that data in a whole bunch of different ways, so I guess that’s the application that Jason is referring to. 

Charles: Okay, well unless someone wants to chime in, I think we’re pretty much done. Thanks, all for participating and I hope this was worthwhile and I look forward to seeing your contributions. 
