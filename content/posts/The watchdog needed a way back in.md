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

*This is a snapshot of a recovery check in December 2026. The normal proxy paths were tested afterward; failure-mode leak protection was not.*

I had a little warning that the power was going out, so I shut down the lab and brought things back after power returned. That sounds straightforward until all the services that depend on other services have to wake up again.

One of the things that came back unhappy was a VPN proxy stack. I have a VPN tunnel container and separate HTTP and SOCKS proxies that use it. There is also a watchdog intended to notice trouble and help recover the stack. The watchdog was reporting failure, which was not exactly what I wanted to see from the thing that is supposed to help when something breaks.

## The green part was not the whole stack

The tunnel container was running and reporting healthy. The two proxy containers were stopped. If I had only looked at the tunnel, I could have called the VPN up while the actual entry points I use were still down.

That distinction matters because these are different jobs. The tunnel provides a network path. The proxy processes accept requests and send them through that path. A healthy tunnel is useful, but it does not prove either proxy is running or that a request can make the complete trip.

The watchdog had another problem. Its requests to the stack manager were being rejected with an authentication error. It could report that something was wrong, but it did not have a working way to ask the manager to perform the recovery. Well crap. A recovery tool that cannot reach the controls is not much help in a recovery.

## Fixing the thing that does the fixing

The watchdog was updated to use the existing protected credentials for the manager, rather than leaving its requests unauthenticated. Then the stack was stopped and started through the manager in the intended order. Afterward, the tunnel and both proxy containers were running and reporting healthy.

I did not want container health to be the last word, though. Requests through the VPN directly and through each of the two proxies succeeded. The three paths reported the same external identity, different from a direct request from the host. That was a useful end-to-end check of the paths I actually cared about, without needing to put the addresses themselves in a blog post.

The watchdog also succeeded when run manually and on its subsequent scheduled invocation. That establishes more than just fixing the authentication error in a file: the recovery check was able to run successfully in its normal scheduled context too.

## Working is not the same as failure-tested

There is still a boundary here. I did not deliberately drop the tunnel and test whether traffic could leak during that failure. I also did not test IPv6 egress. The successful requests show where traffic went while the tunnel was working; they do not prove what happens when it is not.

I am leaving that as a separate test rather than treating a healthy status as proof of a kill switch. This recovery gave me a working stack and a watchdog that can talk to its manager again. It also made the dependency I had missed a lot more obvious: the watchdog needs its own access to work before it can help fix anything else.
