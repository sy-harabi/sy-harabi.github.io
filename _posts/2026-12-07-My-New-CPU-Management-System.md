---
layout: single
title: "My New CPU Management System"
date: 2026-12-07 00:00:00 +0900
toc: true
toc_sticky: true
comments: true

categories:
  - bot-design
tags:
  - cpu
  - economy
  - remote-mining
  - optimization
---

Hello! Recently, I've been rewriting my CPU management system, and I'm quite happy with how it turned out. I'd like to share how it works and what has changed from my previous implementations.

## 1. The Problem

My bot's CPU usage fluctuates quite a bit, mainly because of combat. The amount of CPU I can spend on my economy is therefore constantly changing.

Remote mining is a convenient way to adjust my economy accordingly. When I have spare CPU, I can open more remotes. When I need CPU for something else, I can close some of them.

The tricky part is that opening or closing a remote doesn't immediately change CPU usage.

When I open a remote, my rooms need to spawn creeps, build roads, and allocate haulers. When I close a remote, the existing creeps may still be alive for quite some time.

There is a delay between making a decision and seeing its actual effect on CPU usage. And this delay is not always the same.

This has been the main difficulty in my previous CPU management systems.

## 2. Previous Implementations

### 2.1. Bucket-Based Control

My earlier implementations mainly used the CPU bucket to decide whether to open or close remotes.

The basic idea was quite simple. If the bucket was high, I could afford more remotes, and if it was low, I needed to close some of them.

I tried several variations of this idea, including PD control.

However, I usually ended up with one of two problems: either the bot reacted too quickly, causing large oscillations in the bucket and my economy, or it reacted too slowly, leaving a lot of CPU unused.

I couldn't find a good balance between the two.

### 2.2. Predicting Future CPU Usage

My next approach was to estimate future CPU usage.

For example, if I opened a remote that was expected to consume 3 CPU, I could keep that additional 3 CPU in mind even before its creeps were spawned.

This should, in theory, prevent the bot from opening too many remotes.

Over time, I added quite a few things to improve the prediction:

- Fast and slow exponential moving averages of CPU usage.
- Estimated CPU changes from opening and closing remotes.
- Projected CPU usage considering pending changes.
- Expected CPU changes from other missions.
- Adjustments based on the spawning and expiration of creeps.

Some of these helped, but the system was getting increasingly complicated.

It was particularly difficult to estimate when a CPU change would actually occur. Two remotes opened at the same time could take very different amounts of time to become fully operational.

I kept adding things to improve the estimation, but I wasn't particularly satisfied with the result.

## 3. The New Idea

At some point, I started thinking about the problem a little differently.

Instead of trying to answer this question:

> How much CPU will I use once my previous decisions take effect?

I decided to answer a simpler question:

> Have my previous decisions taken effect yet?

Rather than making frequent, small adjustments based on predicted CPU usage, I make an adjustment large enough to address the current situation in one go. Then, I wait until the effects of that adjustment have settled before making another decision.

Let's say my CPU limit is 300, and I'm currently using 250 CPU.

I open a batch of remotes based on the amount of spare CPU I have, wait until they become operational, and then measure my actual CPU usage again.

If I'm now using 270 CPU, I can open a few more remotes. If I'm already near my limit, I don't have to do anything.

The same idea applies to closing remotes.

I still need to estimate the CPU cost of individual remotes to decide how many to open or close at a time. However, I no longer need to rely on those estimates to determine my future CPU usage.

The basic process is now:

1. Measure CPU usage.
2. Make an appropriately sized adjustment.
3. Wait until the effects of the adjustment have settled.
4. Measure CPU usage again.

Of course, the interesting part is how to determine whether a decision has taken effect.

## 4. Implementation

### 4.1. Checking the State of Remotes

For newly opened remotes, I check whether the necessary infrastructure has been built and whether the room has enough operational hauling capacity.

For recently closed remotes, I check whether the creeps associated with those remotes are gone and whether the hauling capacity has been adjusted accordingly.

This allows me to wait for the actual changes in my economy rather than waiting for a fixed number of ticks.

A remote that becomes operational quickly doesn't need to wait as long as one that takes more time.

There are still some cooldowns between decisions. I also have an emergency closing mechanism in case the bucket gets dangerously low.

### 4.2. Adjusting the Size of Each Decision

I also adjust the number of remotes to open based on how much spare CPU I have.

Currently, when opening remotes, I aim for 95% of my CPU limit and use up to 80% of the remaining CPU budget.

For example, with a CPU limit of 300 and an average CPU usage of 250:

- Target CPU usage: 285
- Available CPU: 35
- Estimated CPU budget for new remotes: 28

As CPU usage gets closer to the target, the amount of change I make becomes smaller.

I also increase the cooldown between opening decisions when I'm close to the CPU limit.

This allows the bot to expand relatively quickly when it has a lot of spare CPU and make smaller adjustments as it approaches the limit.

### 4.3. Opening Weight Decay

There was one problem with the initial implementation.

Initially, I required all previously opened remotes to be ready before opening more remotes.

This worked well when everything went as expected. However, sometimes a remote would take a very long time to become operational.

It could be due to hostile creeps, unfinished construction, or simply other creeps having higher spawn priorities.

Even if most of my new remotes were already operational and I still had plenty of spare CPU, a few unfinished remotes could prevent the entire bot from opening more.

To solve this, I introduced what I call **Opening Weight Decay**.

Instead of treating each unfinished remote equally, I assign it a weight based on how long it has been open.

- For the first 500 ticks, its weight is 1.
- Between 500 and 1,500 ticks, its weight gradually decreases from 1 to 0.
- After 1,500 ticks, its weight is 0.
- If the remote becomes ready at any point, its weight immediately becomes 0.

I allow another opening decision when the sum of these weights is at most 1, provided that the other opening conditions are met.

For example, two remotes that were just opened would have a total weight of 2, so the bot would wait.

However, if both of them had been open for 1,000 ticks, their total weight would be 1, and the bot could open more remotes.

This doesn't mean that I'm treating those remotes as fully operational. I'm just gradually reducing how much they can interfere with subsequent decisions.

Individual rooms still need to satisfy their own hauling capacity requirements.

This turned out to be quite an important part of the new system.

## 5. Why It Works Better

I think the biggest improvement is that I no longer make several decisions based on CPU usage that doesn't yet reflect my previous decisions.

With my older implementations, even a small error in the estimated CPU cost of a remote could accumulate over several opening decisions.

For example, if my bot underestimated the CPU cost of each remote, it could keep opening more until the actual CPU usage finally became too high.

With the new system, even if I underestimate the cost of opening some remotes, I can observe their actual CPU usage before making the next decision.

Another improvement is how the system handles different delays.

I don't need to estimate how many ticks it will take to spawn the necessary creeps or build the roads for every remote. I can simply check whether those things have happened.

Opening Weight Decay solves the opposite problem. If one or two remotes take unusually long to become operational, the bot doesn't have to stop expanding its economy everywhere else.

These changes made the system much less sensitive to the things that were difficult to estimate in my previous implementations.

## 6. Results

Here are the CPU bucket, average CPU usage, estimated net energy income, and active source count over a period of 48 hours.

![CPU bucket, average CPU usage, estimated net energy income and active source count over 48 hours](/assets/images/my-new-cpu-management-system/comparison.png)

Before the new implementation, there were several occasions where the bot opened too many remotes and subsequently had to close a large number of them.

You can also see these fluctuations in both the active source count and energy income.

After introducing the new feedback system, the bucket became much more stable. However, the number of active sources remained around 200 for quite some time, even though there was still spare CPU.

This was the problem I mentioned in Section 4.3.

After introducing Opening Weight Decay, the bot was able to expand its economy further without waiting indefinitely for a few unfinished remotes.

Here is a comparison between two equally long periods of just over five hours: one immediately before introducing the new CPU management system and the other after introducing Opening Weight Decay.

| | Before | After | Change |
|---|---:|---:|---:|
| Average CPU bucket | 8,597 | 9,782 | +13.8% |
| Average CPU usage | 268.7 | 284.1 | +5.7% |
| Average active sources | 181.7 | 257.0 | +41.4% |
| Estimated net energy income per tick | 1,365 | 1,854 | +35.8% |
| Standard deviation of CPU bucket | 2,640 | 374 | -85.8% |
| Standard deviation of net energy income | 204 | 124 | -39.3% |

The average CPU usage increased by only about 6%, while the estimated net energy income increased by about 36%.

Both the CPU bucket and energy income also became considerably more stable.

What I particularly like about the result is that I'm not just maintaining a higher CPU bucket by sacrificing my economy. I'm actually mining more while maintaining a healthier bucket.

## 7. Conclusion

So far, I'm pretty happy with how my new CPU management system behaves.

If you have any thoughts on this approach or use a different method to manage your CPU, I'd love to hear about it.

Thanks for reading!
