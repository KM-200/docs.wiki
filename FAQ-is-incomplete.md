Most www FAQ are complete bogus. Often dishonest, fake, incomplete or plain propaganda.

***
This is an attempt to fix issues with the 0install FAQ, so-called.

***

***

Can upstream authors really be trusted to provide decent quality software?

***
honest FAQ answer:
***
No, of course not. That is why so much retired crapware is on the central mirror.

Also, what is being described an "advantage" below has severe disadvantages.

Example: Say firefox starts to ship bad versions breaking all add-ons, as they did do. Now people start to 0publish legacy-firefoxes supporting those legacy add-ons. Fine - but now some chaos ensues because most likely there will be no coordination and the central mirror is cluttered with firefox releases that no one has an overview over.

The same thing happens in github, where some messenger app may have 200 clones / forks making it hard to keep an overview, which one is actually the best. Might be newest or might be some other fork. 

While in simple cases 0install can be helpful, large projects may be harder to manage.

***


Traditionally, a lot of the QA work that goes on in open source software is done by distributions (such as Debian). They take the `upstream' code from the software authors, and then provide a packaged version to their users. There are then two classes of bugs to worry about: upstream bugs and packaging bugs. Since it's not usually clear to users which bugs are in which category, they tend to report all bugs to the packagers, who often then fix even upstream bugs in their own packages.

The effect of this is that distribution-provided packages are often more reliable than upstream ones (since upstream don't get to hear about many of the bugs), and different distributions have fixed different bugs, with no coordination between them. With Zero Install, bugs get fixed upstream. So, the 'Debian developer' who currently fixes Gimp bugs would still do the same job, but as a 'Gimp developer' instead. Thus, the fixes would benefit everyone, not just Debian users.

Of course, the other reason why packages may be different to the upstream versions is because upstream is slow to respond, uninterested, or known to be careless about quality. In this case, a Zero Install packager can provide a fixed version from their own site and get other people to link to that. The advantage here is that, again, everyone benefits, not just users of one distribution.

***
yeah, except when 200 people do that, everyone has to waste hours to even identify which version is actually fixed.