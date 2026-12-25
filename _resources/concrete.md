---
layout: page
title: concrete math
description: notes from Concrete Mathematics (2019), TJHSST
img: assets/img/stirling_poset.png
importance: 2
notes: notes.pdf
# category: work
# related_publications: einstein1956investigations, einstein1950meaning
---

For me, high school was nearly a decade ago, so why do I display and care about this high school class at all?

This class was my first formal experience where I came to regard combinatorics as having a rich theory to study 
and not just a category of competition math question. In the context of my formal mathematics education, this class
was fairly unique as it was decidedly off the standard calculus track, and it also didn't fully mesh with the loose 
grab-bag of theory and tricks that I had picked up from the competition-based end of high school math either. Getting to
dip into the shallow end of enumerative combinatorics really showed how me how much depth combinatorics has, which is 
something I think is sometimes still missed today. Combinatorics is a serious field of study, and its reputation as
being fairly accessible should make it more broadly-studied, frankly. High school students who are interested in 
mathematics, computer science, statistics, etc. should have access to the opportunity I was afforded to become 
literate in combinatorics, without necessarily having to get exposure to the subject through competitions (which I fear 
sometimes strips mathematics of the fun and play that lives in its history and culture, but I digress). 

Following the same ethos as Donald Knuth's <a href="https://en.wikipedia.org/wiki/Concrete_Mathematics">_Concrete Mathematics_
</a>, this class examined many basic enumerative and decidedly dis-*crete* problems and often leveraged _con_-tinuous methods
like calculus and formal power series to reason about them; hence "*con*-*crete* mathematics". This page is a public repository 
of old, somewhat unpolished class notes that are available for anyone to look at. The notes cover basic enumerative techniques, 
special sequences of numbers (Stirling numbers, Catalan numbers), generating functions, and enough group theory to understand 
Burnside's lemma, among other things. I've chosen to leave these notes in a rough state because I wanted to preserve the integrity 
of the work that our class generated, so likely this contains formatting issues, vague or confusing language, among other things. 
Feedback, corrections, and pull requests are welcome, but may not be accepted if they alter too much of the original structure/work. 

Since graduating, I believe this class faded away during the pandemic, but has returned as a proof-based elementary number theory
class, which is also neat and exciting, but not what the class I took was! Apologies in advance to any current students looking 
for study resources online and found this historical artifact instead. 

Here's the <a href="{{ 'concrete_notes.pdf' | prepend: 'assets/pdf/' | relative_url}}" target="_blank" rel="noopener noreferrer">pdf of notes</a> and corresponding Github repository:
<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
    {% include repository/repo.html repository="blu-bird/concrete" %}
</div>

