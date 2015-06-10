Revizor has interaction with issue trackers. Currently it supports:

* [YouTrack](https://www.jetbrains.com/youtrack/)
* GitHub Issues
* [Atlassian Jira](https://www.atlassian.com/software/jira)

Basically, interaction means two points:

1. Revizor may request a details about any specific ticket
2. Revizor may notify a tracker about review status and provide links to reviews

![Link to Jira issue from Revizor](https://cloud.githubusercontent.com/assets/6038179/6118040/698aa974-b0b1-11e4-93d9-2054a0360d0b.png)

In order to set up connection between Revizor and an issue tracker, you need to provide few properties. The most important is the **issue key pattern** and **url**.

# Create connection with an issue tracker

![Revizor ointegration with Jira](https://cloud.githubusercontent.com/assets/6038179/6178656/f9fc0fe4-b308-11e4-864d-ba061fa52c70.jpg)

## Issue Pattern Key

In order to differ different keys (especially, working with [Smart commits](https://github.com/w32blaster/revizor/wiki/Smart-commits)) you need to specify a pattern for Revizor. The key point is you need to give pattern as specific as possible, especially if you are using few trackers.

Pattern are written as Regular Expressions. Please, use any tools such https://regex101.com/ to help you build your pattern. **Note,** hash-sigh (#) is not included to the pattern!

## One review can have few issue trackers. 

Let's say, you work with private tracker YouTrack and also you have a public module hosted on GitHub. You are using both trackers simultaneously. Youtrack has keys as *"ABBR-[number]"* and GitHub Issues uses only number, like this one *"[number]"*. Thus, when you leave a message under your commit like this one:

```
This is a demo commit message +review #ABBR-07 #23
```

... then Revizor extracts two issue tickets: the **ABBR-07** associated with your YouTrack and **23** associated with your GitHub Issues page. The upcoming reivew will be linked with those two issues. That means:

1. Revizor will send notifications (comment) to both trackers, that the review was created. It will send all the necessary information about that review
2. Both issues will be displayed in the review description area
3. When author will finish review, both trackers will be notified again

It should look something like this:

![YouTrack with Revizor notifications](http://ic.pics.livejournal.com/w32blaster/10219455/97863/97863_original.jpg)


***

Or, the same result in Jira:

![Jira with Revizor notofications](https://cloud.githubusercontent.com/assets/6038179/6125143/facdd47a-b10a-11e4-96ef-3f5058b3050a.jpg)

To find more information about Smart Commits, please refer to the page [Smart commits in Wiki](https://github.com/w32blaster/revizor/wiki/Smart-commits).

## Assign existing reivew to an issue

You can always assign existing review to an issue, by clicking "Assign" button

## Url

URL is a API address of the specified issue tracker. Here are examples of proper URLs for some trackers:

* `https://api.github.com/username/projectname/issues` - for the GitHub. Replace tokents *username* and *projectname* with according values
* `https://youtrack.yourdomain.com` - for YouTrack. You should specify just a base address of your YouTrack
* `https://{projectname}.atlassian.net` - for Jira Cloud or your host in case of self-hosted Jira.

