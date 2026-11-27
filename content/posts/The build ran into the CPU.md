+++
draft = true
date = 2026-11-27T15:00:00-06:00
title = "The build ran into the CPU"
description = "An Astro dependency update turned an illegal instruction into a useful lesson about native packages and older hardware."
authors = ["Zack"]
categories = ["Projects"]
tags = ["astro", "debugging", "linux", "hardware"]
disableComments = true
+++

I was updating the dependencies for a small Astro site when the build stopped with an error I do not see every day: `Illegal instruction`.

My first instinct was that I had made a mess of the update. That was not an unreasonable place to look. A dependency upgrade changes a lot more than the version number in `package.json`, and I had also been checking the Node version used for builds. But an error during an update is not automatically an error in the site's code, and this one needed a little more digging.

The older version of the project built on the same machine. The updated version failed there, but built on another machine. That gave me a useful comparison without telling me exactly what was wrong. It could have been tempting to stop at “old computer can't run new software” and move the build somewhere else. I wanted to know what the computer had actually objected to first.

## JavaScript can bring native code along

Astro is a JavaScript framework, but the build does not necessarily run entirely as JavaScript. Dependencies can include native binaries compiled for a particular operating system and processor architecture. That can make parts of a tool fast, but it also means the machine running the build has to support the instructions inside those binaries.

The machine I was using has an AMD FX-8350. It is old enough that “x86-64” by itself is not a complete description of what it can execute. Different x86-64 processors support different extensions, and a binary can contain instructions that some processors in that family do not understand.

The updated build was terminating with `SIGILL`, the signal Linux uses for an illegal instruction. In an isolated reproduction, a tracing probe caught the failure inside Astro's native compiler binding. The lockfile identified the Linux x64 binding as version 0.5.3. That was much more specific than blaming the whole site or deciding that Node was broken.

Looking at the actual compiler binary with `objdump` showed an instruction named `rorx` at the fault location. That instruction belongs to the BMI2 extension. A CPU feature check showed BMI1 on this machine, but not BMI2. Similar names, different support, and a pretty important difference when the next instruction cannot execute.

The important part was connecting those pieces: the process faulted in the binding, the instruction at that location required BMI2, and the machine did not report BMI2 support. Any one of those facts on its own would have been a much weaker diagnosis. Seeing an old CPU and a failed build is not the same as finding the instruction that caused the failure.

## Working here versus building everywhere

I still wanted to do the work on this machine if I could. Moving all development to a different host would get around the immediate failure, but it would also turn my preferred workspace into a place where I could edit the project without being able to check the build in the normal way.

There were a couple of useful distinctions in the testing. The previous project version built on this machine, and the updated version built on a different machine. A WebAssembly compiler fallback also worked in a test on the older host. That made the fallback worth investigating; it did not automatically make it the project's supported build configuration or prove that every deployment environment would behave the same way.

The other machine was a useful independent build check, not proof that all machines or CI runners would support the native binding. Likewise, successfully installing a package does not mean every instruction in its native dependencies can run on the computer doing the build. Installation and execution are separate tests.

I also do not know why that particular binary was compiled with the instruction it used. The investigation established what happened when this build ran here, not the package maintainer's intent or the compatibility of every release. I do not need to invent an answer to make the failure interesting.

## Where I left it

This was a November 2026 snapshot of one dependency update and one older build machine. The upgrade could be built on another host, and the fallback was promising in a test, but I was not treating the fallback as a finished, verified project-wide fix.

The lesson for me was to keep the boundaries straight. The site source, Node runtime, native dependency, CPU feature set, and deployment runner are related, but they are not the same thing. A build can work in one environment and fail in another without either result being imaginary.

I started with a JavaScript update and ended up looking at an assembly instruction. That was not the afternoon I had planned, but it was a better answer than “the computer is old, I guess.”
