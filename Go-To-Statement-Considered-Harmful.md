#[Go To Statement Considered Harmful] (http://dl.acm.org.ezproxy.falmouth.ac.uk/citation.cfm?doid=362947)

In this paper Edsger put forward the notions of abolishing go to statements from all “higher level” programming languages. The main reason for this seems to be simply making the flow of the program easier to track and understand.
Go to statements do not appear in almost all “high level” programming languages today so it seems that Edsger was successful with his arguments.

Dijkstra seems to be quite a funny shitposter and is said to have once quipped that ``abstract data types are a remarkable theory, whose purpose is to describe stacks'' and that using the word “bug” is a lame attempt by software people to blame someone else by implying that mistakes somehow creep into the software from the outside while the developers are looking elsewhere — as if were not the developers who made the mistakes in the first place.

Since we're using new terms to describe history, I supposed you could consider that Dijkstra's "considered harmful" became somewhat of a meme with supposed articles as "Letter O considered harmful" which I can't find any source for outside of wikipedia [1] and someone claiming they're the author on stack exchange[2]. Something with a more reliable source though is what feels like a passive aggressive argument via letter submissions. The first of which ""GOTO considered harmful" considered harmful" which gives some critical analysis of Dijkstra's own submission saying "It is like butchers banning knives because workers sometimes cut themselves"[3] and mentions the cost and practical implications of avoiding the use of go to statements. This is then followed by """GOTO considered harmful" considered harmful" considered harmful" which may or may not be a joke since I can't access the paper, might be fun to speculate though. With all of these, I'm not surprised Eric A. Meyer felt the need to write “Considered Harmful” Essays Considered Harmful. Eric mentions that it is used to get noticed and make a point about a lesser known topic or make a grand point about an existing one[5]. Where this was the case for the first few and of course Dijkstra's original letter, it has become cliché and boring and only exaggerates the extremes of an argument leading to more debate instead of a consensus[5]. Maybe we should introduce a new essay format starting with the article ""Considered Harmful" Considered Clickbait", or just add to the pile and write an essay called "Clickbait considered harmful".

If you look at the date of this paper (1968) I highly doubt there were any debugging tools available back then. Do you think the presence of such tools reduces the validity of his arguments or is that not a shared opinion?

@article{dijkstra1968letters,
  title={Letters to the editor: go to statement considered harmful},
  author={Dijkstra, Edsger W},
  journal={Communications of the ACM},
  volume={11},
  number={3},
  pages={147--148},
  year={1968},
  publisher={ACM}
}

[1] Wikipedia contributors. Considered harmful. Wikipedia, The Free Encyclopedia. May 29, 2016, 03:00 UTC. Available at: https://en.wikipedia.org/w/index.php?title=Considered_harmful&oldid=722585573. Accessed November 26, 2016.<br/>
[2] Stackoverflow contributors. Letter O considered harmful?. Feb 1, 2016, 18:13 UTC. Available at: http://stackoverflow.com/questions/3902239/letter-o-considered-harmful. Accessed November 26, 2016.<br/>
[3] Frank Rubin (March 1987). ""GOTO Considered Harmful" Considered Harmful" (https://web.archive.org/web/20090320002214/http://www.ecn.purdue.edu/ParaMount/papers/rubin87goto.pdf). Communications of the ACM. 30 (3): 195–196. doi:10.1145/214748.315722. Archived from the original (PDF) on March 20, 2009.<br/>
[4] Donald Moore; Chuck Musciano; Michael J. Liebhaber; Steven F. Lott; Lee Starr (May 1987). "" 'GOTO Considered Harmful' Considered Harmful" Considered Harmful?" (http://cacm.acm.org/magazines/1987/5/10097-acm-forum/abstract). Communications of the ACM. 30 (5): 351–355. doi:10.1145/22899.315729.<br/>
[5] Eric A. Meyer. "Considered harmful essays considered harmful". http://meyerweb.com/eric/comment/chech.html<br/>