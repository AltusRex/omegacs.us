---
title: "Three layers, three checks"
date: 2026-10-15
description: "One check tells you the output is plausible. Three tell you which layer lost the record, and the middle one catches what nothing else does."
tags: [firewall, process, testing]
artifact: "none"
claim: "One verification proves the layer you tested and says nothing about the layers between it and the user."
verified: "The mapper runs all three on every mapping: the source validates on its own terms, the middle layer executes the rules against a simulated network, and the result validates against the destination schema."
---

The debug layer of the game project has a mapper in it, and the mapper exists because the data does not travel straight from the index to the page. A query pulls rows out of the index, a join assembles them, and the page shows the result, so three things sit between what is stored and what I see. When the page shows the wrong thing, any of those three could be the cause, and the page itself cannot tell me which one.

The eval file from last time was about which numbers to watch, and this is the same idea one level down, because a number can look honest at the end and still be wrong about which step produced it. The same bug showed up twice, three releases apart, which is the sort of thing that makes one check at the end feel like a guess. So the checks moved into the mapper, one at each step, and the rest of this post is about what each of them has to prove and why the middle one is the one that gets left out.

## One check can only tell you about one layer

A check at the end asks whether the output looks right, and a missing row does not look wrong. It looks like a shorter list, and a shorter list is also what the page shows when the data honestly has fewer rows in it. That is the trouble with verifying at the boundary: the result is the one place where three different problems produce exactly the same evidence, so a passing check tells me the page rendered and nothing about whether it rendered everything.

## The three checks the mapper runs

The mapper proves each layer to itself before it hands the result on.

1. The source validates on its own terms. The rows are read straight from the index rather than through the join, so the answer does not depend on the layer under suspicion.
2. The middle layer shows its own work. The join reports what it received and what it emitted, because "that part works" is an assumption rather than a measurement.
3. The result validates against the source of truth. The assembled output is compared with where the data actually lives, since a copy checked against a copy only proves the copy.

Each check asks a different question, and that is the point. One passing check says one layer is sound. Three passing checks say the layer between them is not quietly dropping anything.

## The middle layer is the one that gets skipped

It is the only check that has to prove what happened between two steps that already reported success, and it is where the records disappear, because the steps either side are both honest about what they handed over. A join that reports twelve rows in and twelve rows out has done its job whether or not those are the right twelve.

## The same shape on a firewall migration

The remapper I built at work is the same idea with more at stake. It reads a config dump from the firewall being replaced and validates it against the schema it was written for, so a config that is malformed or inconsistent never reaches translation. Then it runs those rules through a virtual network tester that simulates the site-to-site and client VPNs. That middle layer does the job the join does in the game, and it is the only place that finds settings which are present but doing nothing, or present and faulty, because a config can be valid and still be wrong.

From there the checked config is translated into the destination vendor's schema, with that vendor's own API documentation as the source of truth rather than my memory of it, and the whole pass runs again in the new syntax. A translation that reads correctly is not the same as a translation that will carry traffic, and the second pass is what tells the two apart.

## The rule

Every layer gets a check, and if I cannot point at the check for a layer then that layer is unverified, whatever it is built on. What the mapper hands over is a result that was proven at each step rather than a result that happened to look right at the end, and saying a layer is unverified out loud is still cheaper than finding out in a release.
