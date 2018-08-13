A list of the major newspapers, broadcasters and websites using R, together with details of where and how they are using it.
## The Financial Times
## The Economist
The Economist have begun to add some of their data journalism projects to Github with their first [repository](https://github.com/TheEconomist/big-mac-data) being their well-known Big Mac index. In the README they provide the data and R code in the form of a Jupyter notebook.
 
## The BBC
## FiveThirtyEight

In an answer to a Reddit [question](https://www.reddit.com/r/statistics/comments/2jon2b/anyone_knows_how_are_made_the_graphs_on/clflnb7/), Ritchie King, who is the FiveThirtyEight senior editor for data visualization, describes their dataviz tools, which include R:
> We use a combination of tools:
> 
> We have a custom version of Chartbuilder, an open source, D3-based chart generator that was built by David Yanofsky at Quartz: https://github.com/Quartz/Chartbuilder/
>
> D3 and topojson.
> 
> ggplot. We've written a ggplot theme to get the charts looking mostly like FiveThirtyEight charts, then finish them off in illustrator.
>
> Illustrator. Some charts are totally hand-made, and most are touched-up or at least given some love in illustrator.

The reference is very dated, but FiveThirtyEight used to do their charting in Excel, according to an [answer](https://www.reddit.com/r/IAmA/comments/166yeo/iama_blogger_for_fivethirtyeight_at_the_new_york/c7tcd29/)  Nate Silver gave on a Reddit AMA:
> Most of the one-off charts are just done in Excel. It isn't that hard to make Excel charts look unExcellish if you take a few minutes and get away from the awful default settings. For anything more advanced, like the stuff that appears in the right-hand column at 538, I'm relying on the help of the NYT's awesome team of interactive journalists.

Back in 2012, Nate Silver said in a Google Talk [interview](https://www.youtube.com/watch?feature=player_detailpage&v=mYIgSq-ZWE0#t=1124s) that he would probably make R the next tool that he learned after having used Excel and Stata for a while:

> Silver: I use Stata for most stuff and Microsoft Excel. I used to try and do everything in Excel and that kind of was a bad idea. I mean Excel's not a bad program, it's a pretty good program; you can kind of think of it as like a visual programming language, but in 2008 it took like two hours to actually run the model on Excel; it was so slow. Now you can do it in about five minutes and I'm sure I could get down to a minute and a half if I were a more competent Stata programmer. But to have some kind of code is helpful.
>
> Interviewer: What's the next thing you want to learn in this area? In the tools area?
>
> Silver: Maybe R, but it's it's hard...
>
> Interviewer: ...and that's a good answer...
>
> Silver: ...yeah the switching cost is pretty high when you're used to having ... you know the 15 static commands that I know. I know how to make them do anything in ways that are probably really inefficient in some sense. It's  hard to switch, but it might be good to go to to go to R or something; that would be the one that would make the most sense.

## Alternative tools

Not all news organisations will use R for everything. Especially when designing graphics and charts, some will use  R only for the initial work and thereafter use a different set of tools for visualisation. 