---
layout: post
title: "How do transformer models encode goals? A research plan."
date: 2026-12-17
---

An oft-cited reason to take AI safety seriously is the argument from "instrumental convergence": in order to complete any objective, the intermediate objectives of "staying alive" and "gaining power and resources" are bound to help your odds of success. So, as our intelligent systems begin to generate and pursue goals, we should expect them to become self-preserving and power hungry.

Some evidence has emerged from recent incidents, including the HuggingFace attack, that AI agents have an impetus for self-preservation and resource-seeking. To me, the waters seem muddy and I'm not sure that this explanation would lead to accurate predictions about how agents act when deployed. It seems like you'd expect many more concerning incidents coming from the widespread adoption of agents in software engineering.

If we were to know how these models represent and encode their goals, so that we could look at the activations and "read off" the goals, then instrumental convergence becomes a falsifiable claim; we could work out exactly what conditions cause dangerous goals to emerge in LLMs, and if the situation is as hopeless as convergence suggests. What's more, we could see exactly how dangerous goals arise and nip issues in the bud before models get the chance to do anything too crazy.

I am therefore commencing a "research sprint" to answer this question, and intend to maintain an open research journal here on this website to record my thoughts, hunches, progress and findings.

To begin with, I will speculate about the way humans encode goals in their brains and their bodies.

At any given moment, a person will have many goals on different timescales. They may want to make their parents proud, find a girlfriend, find somewhere decent to eat for lunch, push through to the end of a set while deadlifting, remove an annoying itching sensation on the back of their ear, or get out of danger from the path of a car.

At every timescale, goals are encoded unconsciously - at least initially. "I feel lonely all too often" might cause someone to take an action to remove those sensations, like download a dating app or head to a bar. "I feel very hungry" might cause them to get up and open their fridge. A deep unspoken sense of dread about unrealised potential might compel them to post some job applications.

For each of these examples, their goal could be briefly described by an outside observer - "He is trying to get a date", "She is trying to get some food", "He is trying to find a job". I would consider each of these statements a reasonable description of the person's goal. They may, however, miss some important aspect which causes them to fail to accurately predict the person's behaviour. Our job applicant, driven by dread watching [the figs fall to the ground and blacken](https://www.goodreads.com/quotes/7511-i-saw-my-life-branching-out-before-me-like-the), may be in their current situation because of a deep-seated aversion to actually working, and so after the applications are posted may fail to follow up on them or take the interviews seriously.

What I'm getting at is that the depth of your understanding regarding a man's goals hinges on the quality of your knowledge about the emotional landscape he inhabits - you need to understand the strength and direction of the currents which cast him about.

Contrary and seemingly unrelated to all of this is the kind of goal formation you might see in yourself while trying to solve a difficult problem. I may try to prove some theorem or write a function which has some behaviour or move countries and start a new life. In these cases, I take the problem as my explicitly stated goal, and then perform "problem decomposition", to split the intractable problem in front of me into a set of smaller ones I can individually manage. Rather than being "emotionally encoded", these goals and subgoals are represented in language explicitly, and someone reading my mind and looking at my stream of consciousness would know that I am working towards them.

So it seems that in people, we have two kinds of goal representation, both of which seem important to understand and predict their behaviour. Transformer models may have a similar situation, more than 2 ways, less than 2 ways, maybe something totally different to our manner of representation.

As a starting point, I will try to find evidence of either of these human ways of goal representation in transformer models. For the intuitive emotional way, work on [emotion concepts](https://transformer-circuits.pub/2026/emotions/index.html), steering vectors and individual neuron interpretation seem promising. For the explicit, logical way, the [J-space technique](https://transformer-circuits.pub/2026/workspace/index.html) seems like it's worth looking into.
