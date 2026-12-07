---
title: "Build the eval before the fix"
date: 2026-09-15
description: "Bad loans fell 73%, and the same run showed the fix starved the traders who rescue failing towns. That is why I read numbers instead of only watching behavior."
tags: [process, simulation, testing]
artifact: "none"
claim: "Every fix gets two sets of numbers, the ones it should move and the ones it must not, each with a delta I am willing to accept."
verified: "Headless run, 100+ in-game days, fixed seed, before and after the loan fix."
---

The project is a game built around an economy of small towns. Most of them produce a couple of things and need everything else, so traders carry goods between towns and settle the difference on credit, and the lending side of that is where most of the trouble lives. I was chasing bad loans, the ones a town never pays back, and the fix I had written was meant to cut how often the lending side ended up holding one.

Most of what this project produces is code. The habit worth keeping came from one line of output that I read before I had decided the fix was any good.

## What a headless run actually is

A headless run plays the sim with no camera and nothing for me to touch, on a fixed seed, for a hundred in-game days or more, and then it writes the numbers out and stops. The result is the same whether or not I am paying attention, which is the whole reason I stopped testing by hand. I see what I expect to see, and an hour of that tells me almost nothing about whether the odd thing I noticed was rare or whether I was simply unlucky.

## The number I was watching

Bad loans were the thing I set out to fix, and the fix cut them by 73%, which is a good number and the sort that ends up on a portfolio page. The trouble with a number like that is that it only ever describes the thing I was already looking at.

## The number I was not watching

Rescue credit is what keeps a town from folding when it runs short. After the fix, fewer loans failed while the traders who extend that credit quietly lost the ability to help.

Nothing crashed and no test failed, because nothing I had written down described the thing that was going wrong. The number that would have told me was sitting in the same output for a hundred in-game days while I read the one beside it.

## What changed

The change that mattered more than the fix was in where the numbers come from. The game already had composite figures built into it, scores that folded several things together into one value, and a composite hides which part of it moved. I now build instrumentation that reports the raw quantities underneath those scores, and I judge a change from those deltas rather than from a single number that quietly absorbed it.

So the fix now starts with a small eval file rather than a patch. Every metric in it is either one I want to change or one I want to leave alone, and each one gets a delta I am willing to accept, which turns a vague feeling that the numbers look better into a win condition and a lose condition the run can score on its own. A headline metric that moves inside its delta is a win only if every guard metric stays inside its own, and a guard metric that drifts too far fails the build in the same way the headline one passing succeeds. None of that is clever, but it has caught more than the clever things I have tried.

The same shape turns up in the tools, where a query returns rows, the rows are correct, and the story they tell is wrong, because the index has the data and the page shows the data and the join in between drops the one record that mattered. Every layer passes the check it was given.

## What I got out of it

What I got out of it was a process rather than a single fix: run it long, keep the raw numbers instead of a composite, write down the ones I want to move and the ones I cannot afford to move, set an acceptable delta for each, and let the run decide whether the change was a win.
