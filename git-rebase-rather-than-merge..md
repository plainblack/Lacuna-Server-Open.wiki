Up until the date of this document (Dec 2012), the plainblack/Lacuna-Server-Open (pb-ls-open) repository has been managed by responding to pull requests and merging in changes from various developers.

If you look at the network graph for this period you will see that it is a complicated network of changes and merges. It is very difficult to follow back the history to see where or why a change was made.

I would like to propose a different approach which has the advantage of keeping a linear history and a much less cluttered network graph, at the cost of a little extra work and care whilst managing pull requests.

I will assume you have a development environment set up with your own repository on github (my-ls-open) which is a fork from the plainblack/Lacuna-Server-Open repository (pb-ls-open).

