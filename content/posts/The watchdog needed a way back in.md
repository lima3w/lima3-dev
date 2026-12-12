+++
draft = true
date = 2026-12-04T15:00:00-06:00
title = "The watchdog needed a way back in"
description = "A power interruption exposed the difference between a healthy VPN tunnel and a working proxy stack, and between detecting a problem and being able to fix it."
authors = ["Zack"]
categories = ["Homelab"]
tags = ["self-hosting", "containers", "monitoring", "vpn"]
disableComments = true
+++

*This is a snapshot of a recovery check in December 2026. The normal proxy paths were tested afterward; automatic recovery from a new fault and failure-mode leak protection were not.*

I had a little warning that the power was going out, so I shut down the lab and brought things back after power returned. That sounds straightforward until all the services that depend on other services have to wake up again.

One of the things that came back unhappy was a VPN proxy stack. I have a VPN tunnel container and separate HTTP and SOCKS proxies that use it. There is also a watchdog intended to notice trouble and help recover the stack. The watchdog was reporting failure, which was not exactly what I wanted to see from the thing that is supposed to help when something breaks.

This was not a story about one container refusing to start. There were two different questions hiding in the same failure: were the paths I use actually working, and could the watchdog reach the controls it needed if they were not?

## The green part was not the whole stack

The tunnel container was running and reporting healthy. The two proxy containers were stopped. If I had only looked at the tunnel, I could have called the VPN up while the actual entry points I use were still down.

That distinction matters because these are different jobs. The tunnel provides a network path. The proxy processes accept requests and send them through that path. A healthy tunnel is useful, but it does not prove either proxy is running or that a request can make the complete trip.

![Simplified diagram: HTTP and SOCKS proxy paths depend on the tunnel; separately, the watchdog needs authenticated access to the stack manager for recovery.](/images/watchdog-recovery-check.svg)

The diagram is a simplified view of the two relationships that mattered here, not a network map. The proxy paths depend on the tunnel. The watchdog depends on being able to talk to the manager. Those dependencies are related during a recovery, but a green check on one does not automatically verify the other.

The initial container states narrowed down the problem, but they did not tell me exactly why the proxies had stopped. I am not going to turn the order in which I found things into a confident root cause for every part of the outage. What the watchdog was saying was more specific: its requests to the stack manager were repeatedly getting HTTP 401 responses. They were missing authentication.

That was a separate problem from whether the tunnel itself was healthy. The watchdog could run and report a problem, but the manager was rejecting its requests. Well crap. A recovery tool that cannot reach the controls is not much help in a recovery.

## Fixing the thing that does the fixing

The watchdog was updated to use the manager credential that already existed in protected storage. The answer was not to make the manager accept unauthenticated requests; it was to give the recovery process a protected way to authenticate. I am leaving the credential and the local implementation details out of this post.

After that, the stack was stopped and started through the manager in its intended order. The tunnel and both proxies were then running and reporting healthy. The recovery was performed through the manager; I did not prove that the watchdog independently noticed a fresh fault and executed that restart on its own.

That difference is easy to blur when the end result looks good. Changing the watchdog fixed an access problem. Using the manager restored the stack. Checking the services afterward established that they came up healthy. Those are useful pieces of evidence, but they are not the same as watching the complete automatic recovery sequence happen from a deliberately broken state.

## Following a request all the way through

I did not want container health to be the last word, though. A process can be running without being useful to the thing trying to use it. In this case I cared about three paths: a request through the VPN directly, one through the HTTP proxy, and one through the SOCKS proxy.

All three requests succeeded and reported the same external identity. A direct request from the host reported a different identity. I did not need to publish the addresses to make the comparison useful; the point was that the two proxy paths agreed with the VPN path rather than the host's direct path.

That gave me more confidence than a list of running containers alone. It exercised the entry points and checked the observed egress while the stack was healthy. It still describes those particular requests at that particular time, not every application, destination, or future restart.

The watchdog also succeeded when run manually and on its subsequent scheduled invocation. Its failure count was zero, and the timer was enabled and active. The scheduled run mattered because a successful manual invocation alone would not tell me that the normal timer was firing successfully. It did not, however, establish automatic remediation: both successful watchdog runs followed the manual restoration, so they were not tests against a newly broken stack.

## Working is not the same as failure-tested

There is still a boundary here. I did not deliberately drop the tunnel and test whether traffic could leak during that failure. I also did not test IPv6 egress. The successful requests show where traffic went while the tunnel was working; they do not prove what happens when it is not.

A forced-failure test would need to ask a different question: with the tunnel unavailable, do the paths that should depend on it fail closed rather than finding some other way out? That is worth testing separately and carefully. A healthy status, a successful request, and a working scheduled check are not substitutes for that result.

For now, I have a working stack, successful normal-path requests, and a watchdog that succeeded manually and on its schedule after its access was repaired. I do not have a demonstrated automatic recovery from a fresh failure or a demonstrated kill switch under failure. The outage made the dependency I had missed a lot more obvious: the watchdog needs its own access to work before it can help fix anything else.
