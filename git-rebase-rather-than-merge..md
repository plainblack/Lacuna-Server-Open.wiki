### Outline of the problem ###

Up until the date of this document (Dec 2012), the plainblack/Lacuna-Server-Open (pb-ls-open) repository has been managed by responding to pull requests and merging in changes from various developers.

If you look at the network graph for this period you will see that it is a complicated network of changes and merges. It is very difficult to follow back the history to see where or why a change was made.

Here is a typical example.

    A---B---D        pb-ls-open/develop
         \
          C          my-ls-open/develop

This shows the Network Graph for the develop branch. (pb-ls-open represents the plainblack/Lacuna-Server-Open repository and my-ls-open represents (say) my own icydee/Lacuna-Server-Open repository.

What happened is that I did a pull from pb-ls-open when **B** was at the **HEAD** and applied my changes, **C** to my own git repository. In the mean-time pb-ls-open was updated (by someone else) with commit **D**.

If I now submit a pull request from my repository, and if that request is managed by clicking the pull button in github, it creates a merge as follows.

    A---B---D----E   pb-ls-open/develop
         \      /
          C---/      my-ls-open/develop



I would like to propose a different approach which has the advantage of keeping a linear history and a much less cluttered network graph, at the cost of a little extra work and care whilst managing pull requests.

I will assume you have a development environment set up with your own repository on github (my-ls-open) which is a fork from the plainblack/Lacuna-Server-Open repository (pb-ls-open).

