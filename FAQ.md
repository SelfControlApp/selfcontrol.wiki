## Q: Are there any instructions? 
TheNextWeb wrote some basic instructions with pictures. [[http://thenextweb.com/apps/2011/04/02/serenity-now-be-more-productive-with-selfcontrol-for-mac/]]

## Q: I don't get it, how do I block Facebook?

1. Open SelfControl and click "edit blocklist"

[[http://visitsteve.com/foryou/eyebeamdev/first%20question-1_step.png]]

2. Add sites by pressing the + button and typing them in (i.e. facebook.com)

[[http://visitsteve.com/foryou/eyebeamdev/first%20question_2-step.png]]

3. Set the timer for 15 minutes and try to visit Facebook.

[[http://visitsteve.com/foryou/eyebeamdev/first%20question_3-step.png]]

Add more sites you'd like to block and get busy.

## Q: How do I disable SelfControl once it has started?

You can't.  That's the idea.  Just wait.

**"But, but but..."** you say.

Seriously, chill out. It's not the end of the world. The timer will run out and you will have your internet again. In the meantime, curl up in a ball under your desk and rock back and forth for a while, maybe that will make you feel better?

## Q: I deleted the application, will that do anything?

No.

## Q: The block is over but I still can't access the site or can only access part of it, how can I fix it?
Try:
1. Refreshing the page. 
2. Clearing your cache
3. Restarting your browser

If that doesn't work, set the timer for 1 minute, do another block, and try again once the time has expired.

## Q: I blocked a website with SelfControl but I can still access the site, what do I do?
First, try:
1. Refreshing the page. 
2. Clearing your cache

If that doesn't work, SelfControl blocks websites based on the machine the site is hosted at, not the actual website address.  Sometimes this won't work that well.  Try adding other subdomains of the website (e.g. new.facebook.com in addition to facebook.com).

## Q: SelfControl's timer is at 00:00 but it hasn't stopped blocking and I can't start a new block. And I'm freaking out!!!

This is a bug that happens occasionally. Get in touch via visitsteve.com/contact and we'll send you a fix.

In the meantime: chill out, take some deep breaths, and get some perspective. People lived without the internet before, and you will too!

## Q: Ok, I ran the SelfControl Killer Application, but now I can't do a new block!

Change the time of the block and add something to the blacklist, then try again.

## Q: Can I specify ports instead of web addresses?

Yes. using :port or *:port notation, gives some flexibility. For example, if you wanted to run torrents and do nothing else, the following steps might help:

1. Set as a whitelist
1. Add an entry for *:6881, or whatever port number your client is set to use (check your settings).
1. Add entries for the trackers you use, for example to allow The Pirate Bay you would add tracker.thepiratebay.org:80.
1. Add any other things you want to whitelist.
1. Start! You can use File—> Save to save blocklists for easy loading later.

##Q: Can I save my blacklists and whitelists?

Yes. Under File > Save. Or Command-S. Just like saving everything else on a mac.

Maybe you could even post the file on your website to share. Unless it's embarrassing.

## Q: Are you planning on making a Windows version? or Can you add ________ feature that I think is really important?

No! We're not your personal computer programmers! BUT hey, you could do it. This is a free and open source project and you are welcome to alter the software however you like. Or you could hire someone to. It might cost less than you expect. We'd also be interested in seeing your code and incorporating your possibly awesome ideas so consider forking the project here on github.

We have a ticket to track progress on the windows version:
[[http://dev.eyebeam.org/projects/selfcontrol-app/ticket/242]]

And here's some code: [[https://github.com/shriphani/WinSelfControl]]