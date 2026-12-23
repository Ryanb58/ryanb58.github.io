---
url_history:
  - /2026/12/22/2026-12-22-you-don-t-know-until-it-s-used/
date: 2026-12-22 08:27:00-08:00
title: You Don't Know Until It's Used
published: true
tags:
- product design
- user research
- feature development
- product feedback
---

Designing a product or feature can be fun.

It's also surprisingly easy to get it wrong.

You design a workflow that makes perfect sense to you, only to find out it doesn't quite work for the human using it.

Why?

Because you're not the one doing the work that flows through it.

You hear about a customer request in passing, in the parking lot after standup. A PM asks all the right questions and writes up a ticket, but neither of you has actually watched the customer do the work.

I've seen this play out time and time again, year after year. Yet we keep doing it. Then performance reviews get uncomfortable when the features we shipped didn't have the impact we expected.

At Provn, we ran into a similar situation when customers asked us for stages. They wanted a way to put candidates into buckets as they moved through the hiring process.

The trouble was, we didn't know which stages would actually work for our customers.

We could have built a fully customizable system and let every employer define their own. But that would have introduced one or more *wicked features*, the kind of feature that every other feature has to account for.

If employers eventually started building automated workflows around those custom stages, that decision could have become a one-way door. We also weren't ready to take the leap into becoming an applicant tracking system.

So we built candidate tagging instead.

Employers could group candidates and filter by tag. It gave them enough flexibility to accomplish what they needed while leaving us room to change course.

We demoed the feature throughout development, collected feedback, and iterated before launch. Feature flags gave us control over the rollout.

Had we designed the entire pipeline from a ticket alone, we might have ended up building a much larger system that nobody was ready to own.

When you give humans an opportunity to try a workflow in the context of their actual work, the missing steps tend to reveal themselves pretty quickly.

Build that into your development process from the get-go.

Build stuff in sandboxes.

Watch humans use it.

And leave yourself enough room to get it wrong and try again.

Enjoy this AI generated comic strip:

![Comic-Strip-Iterating-Stages-To-Tags](/static/uploads/8d7b7710fa8fce289fcf955579a5a85ab5818c3b6660aff16cb170b08b68727b.webp)
