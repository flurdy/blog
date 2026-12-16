---
layout: post
title: "Drop-In Huddles, avoiding AI silos"
slug: drop-in-huddles
description: "We kept a Slack huddle open for hours a day. We worked on different tickets, dropped in and out, and learnt how the others used their AI agents."
date: '2026-12-10T16:25:00.000Z'
author: flurdy
tags:
- remote
- team
- AI
- collaboration
- mob
---

## The meandering standup

The standup on my new engagement is chattier than I'm used to. The actual updates don't take long, but the standup does. Quite deliberately.

Most of us turn up at 10:00 or a few minutes after. We don't get round to the updates until at least ten minutes in.

We're all remote and I like the relaxed setup. You get to know the people you work with a bit better.

A colleague called it the "meandering standup". It reminded me of another team I was on recently. Our conversations meandered on for hours whilst we worked. We dipped in and out of what I'd call a drop-in huddle.

## Drop in, drop out

We had a Slack huddle open for hours each day. It was a big team, but usually only four or five of us were in the huddle, mostly developers and testers. Designers and managers dropped in too.

People would join when they were available, then drop out for lunch, meetings, school runs or just when they wanted to concentrate on their own for a while.

I can't think of many other meetings I'd willingly go back to after a long lunch.

## Not a mob, not a pair

We'd be in the same huddle working on different tickets. If anyone got stuck, they could simply ask.

Now I have [ranted at some length about occasional pairing]({{site.baseurl}}/2017/03/pair-first-pair-always-never-occasionaly.html). Asking somebody for help when you get stuck hardly constitutes pair programming. And we weren't [mob programming]({{site.baseurl}}/2026/02/mob-together-when-ai-joins-the-team.html) either, as we'd have several stories on the go at once.

What I hadn't appreciated was how much I'd pick up about somebody else's ticket without working on it. By the time they asked a question I often knew what they were on about.

## Swarm, then spread out

There'd usually be one main story and whoever was working on it would share their screen. Somebody working on a related ticket might share theirs as well. (You can share two screens at once in a Slack huddle.)

We'd often swarm on the main story for a while. Then one by one we'd go back to our own tickets, still in the same huddle. We'd go back and forth like that all day.

## Agents working, people collaborating

The big difference from similar huddles I've been in over the years was that this time our AI agents were doing most of the grunt work.

So quite a lot of the discussion was about what we were asking Claude to do. We'd suggest changes to each other's prompts as we wrote them.

For example, did we not fix a similar bug a few months ago? Get the agent to dig out that fix, use a skill or an MCP server to find the logs, and see if there's a pattern. Or could we get a couple of subagents to investigate different parts of the problem in parallel?

I doubt I'd ever arrange a meeting or start a thread to discuss a prompt I hadn't finished typing.

I certainly learnt a lot about how the others used their agents. And I got to show them how I'd set up my own tools and skills to automate some of the things I do every day.

## No AI silos

I often see developers working away on their own tickets with their own AI agents. Which, come to think of it, is exactly what I've just described us doing.

The difference is I could see what you were asking your agent. And I could chip in.

I've been [complaining about the lack of context in code reviews]({{site.baseurl}}/2013/11/code-review-with-people-you-dont-like.html) for years. I could review every pull request you raise and still have very little idea how you use your agents. Most of that work [disappears into your chat history]({{site.baseurl}}/2026/09/the-agent-council-stopping-together.html).

You might share some of it in an AI enthusiasts' Slack channel or at a meetup. I probably would. Though I'd be inclined to pick something clever that worked.

Share my screen for a few hours and you get to see the rest of it as well.

## Less waiting

Even when pairing, the two of you can spend a fair bit of time waiting for a third person.

In a drop-in huddle, quite often the person whose approval I needed on a pull request had already seen the change take shape. They could review it there and then. We could have several people testing it at the same time.

Then there's the one person with access to a particular system. If they were in the huddle we could just ask them. If they weren't, one of us could chase them up whilst the others carried on.

Or better still, invite them into the huddle for a bit.

## Cabin fever

Of course I didn't always drop back in after lunch because I needed a pull request approved. Quite often I just fancied the banter.

You can spend a fair chunk of your day on video calls when you work from home and still get cabin fever. Especially if you only ever talk about work.

Not every conversation in the huddle was about work. Far from it.

## How it started

We stumbled across this way of working after a few critical security incidents. We had some long-running Slack huddles with people from across the company. We got the fixes out rather quickly.

It worked so well that our little pod carried on doing much the same thing afterwards, with considerably less urgency.

People working together is hardly revolutionary. Even remotely, we have been jumping into short huddles for years. But usually we would end the huddle as soon as we sorted out the problem, or even sooner once everyone knew what to do on their own.

This time we didn't hang up.

I was apparently [banging on about IRC]({{site.baseurl}}/2010/10/why-irc-is-essential-for-distributed.html) back in 2010. One of the advantages of asking a question in a team channel was that I didn't need to know who to ask.

These days I know exactly who to ask. Claude. The snag is that the rest of you never hear the question.

Unless you're in the huddle.

## Future tooling

I'd quite like to be able to do the equivalent of saying "Shall we take this next door?"

If two of us get into a lengthy discussion about a bug of little interest to the others, we could splinter off into a little subhuddle. The others could see where we'd gone and wander in if they fancied it. Once we'd sorted it out we'd wander back into the main huddle, without interrupting whatever was going on in there.

Or I might just want to pull up a chair next to you for a few minutes. Whilst you're showing the others how to reproduce the bug, you could let me follow what your agent is up to without having to keep switching windows.

Mind you, back in 2009 I [had a good rant about open-plan offices]({{site.baseurl}}/2009/12/islands-and-lagoones-office-open-plan.html). My preferred arrangement was a room with three to six people who worked together. Much the size of our huddle, come to think of it.

I'd still like to be able to shut the door.

## Make room for it

If you're already in a huddle sorting something out together, try staying on the call afterwards. Get on with your own tickets. You don't have to talk all the time.

See who sticks around and who drops back in after lunch.

*Drafted with AI assistance; written by me and importantly the opinions are mine.*  
{:.post-photo-license}
