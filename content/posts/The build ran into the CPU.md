+++
draft = false
date = 2026-11-27T15:00:00-06:00
title = "The build ran into the CPU"
description = "An Astro dependency update turned an illegal instruction into a useful lesson about native packages and older hardware."
authors = ["Zack"]
categories = ["Projects"]
tags = ["astro", "debugging", "linux", "hardware"]
disableComments = true
+++

I was updating the dependencies for a small Astro site when the build stopped with an error I do not see every day: `Illegal instruction`.

![Close-up of an exposed processor die and its fine gold bonding wires.](/images/posts/astro-illegal-instruction/processor.jpg)

*Illustrative stock photo via [Unsplash](https://unsplash.com/photos/a-close-up-of-a-computer-processor-chip--QALfjTlhTE); not the processor used in this investigation.*

My first instinct was that I had made a mess of the update. That was not an unreasonable place to look. A dependency upgrade changes a lot more than the version number in `package.json`, and I had also been checking the Node version used for builds. But an error during an update is not automatically an error in the site's code, and this one needed a little more digging.

The older version of the project built on the same machine. The updated version failed there, but built on another machine. That gave me a useful comparison without telling me exactly what was wrong. It could have been tempting to stop at “old computer can't run new software” and move the build somewhere else. I wanted to know what the computer had actually objected to first.

## JavaScript can bring native code along

Astro is a JavaScript framework, but the build does not necessarily run entirely as JavaScript. Dependencies can include native binaries compiled for a particular operating system and processor architecture. That can make parts of a tool fast, but it also means the machine running the build has to support the instructions inside those binaries.

The machine I was using has an older x86-64 CPU. “x86-64” by itself is not a complete description of what it can execute. Different x86-64 processors support different extensions, and a binary can contain instructions that some processors in that family do not understand.

That distinction matters because the failure did not have to be in a page I had edited. The build starts in a familiar JavaScript environment, but a compiler dependency can cross into a precompiled native module. Once it does, the instructions in that module have to work on the processor actually doing the build. The fact that the package was for Linux x64 was necessary, but it was not the whole compatibility story.

Here is the path that mattered in this particular investigation:

```text
Astro build
    |
    v
native compiler binding  -->  instruction: rorx  -->  requires BMI2
                                                        |
                                             CPU does not report BMI2
                                                        |
                                                 SIGILL / build stops
```

That is a simplified picture of the failing path, not a diagram of every part of Astro. A processor feature mismatch is also not the only possible explanation for `SIGILL`; it is the one the evidence pointed to here.

## Finding the instruction

The updated build was terminating with `SIGILL`, the signal Linux uses for an illegal instruction. That tells me how the process stopped, not which dependency caused it. A package update, the Node runtime, and the site's own code were all in the neighborhood, so the next step was to narrow the failure rather than choose a culprit by association.

The investigation reproduced the crash in a scratch copy, with core dumps disabled. The process exited with status `132`, consistent with the illegal-instruction signal. Using a copy mattered: it made it possible to investigate the failure without turning the project itself into a collection of debugging changes.

A tracing probe followed the failing process and caught the fault inside Astro's native compiler binding. The package was `@astrojs/compiler-binding-linux-x64-gnu`, version `0.5.3`, and the loaded file was `astro.linux-x64-gnu.node`. The reproduction used Node 22.23.5. That was much more specific than blaming the whole site or deciding that Node itself was broken.

The next question was what the processor had actually been asked to execute. Looking at that compiler binary with `objdump` showed the following at the reported fault offset. This is the relevant instruction, shortened to leave out unrelated paths and surrounding output:

```text
a8d7c: c4 e3 7b f0 c9 10    rorx $0x10,%ecx,%ecx
```

I do not normally need to read assembly to update a website. In this case, though, the instruction name was the useful part. `rorx` belongs to the BMI2 extension. A direct CPU feature check showed BMI1 support, but not BMI2. Similar names, different support, and a pretty important difference when the next instruction cannot execute.

The important part was connecting those pieces: the process faulted in the binding, the instruction at that location required BMI2, and the machine did not report BMI2 support. Any one of those facts on its own would have been a much weaker diagnosis. Seeing an old CPU and a failed build is not the same as finding the instruction that caused the failure.

The successful build on the other machine also made more sense after that. It showed the updated project could build in that environment; it did not by itself identify why the first machine failed. The tracing and feature check supplied the missing link. Equally, the older project building on the first machine did not guarantee that a newly selected native dependency would use the same instruction set.

## Working here versus building everywhere

I still wanted to do the work on this machine if I could. Moving all development to a different host would get around the immediate failure, but it would also turn my preferred workspace into a place where I could edit the project without being able to check the build in the normal way.

A WebAssembly compiler fallback worked in an initial test on the older host, but a later clean, repeatable setup still crashed. That made the fallback worth investigating, not a supported build configuration or a proven fix for every deployment environment. A test of an alternative path and a permanent change to the project's build are different things. I was not treating the former as proof of the latter.

The other machine was a useful independent build check, not proof that all machines or CI runners would support the native binding. Likewise, successfully installing a package does not mean every instruction in its native dependencies can run on the computer doing the build. Installation and execution are separate tests.

I also do not know why that particular binary was compiled with the instruction it used. The investigation established what happened when this build ran here, not the package maintainer's intent or the compatibility of every release. I do not need to invent an answer to make the failure interesting.

## Where I left it

This was a November 2026 snapshot of one dependency update and one older build machine. The upgrade could be built on another host, and the fallback was promising in a test, but I was not treating the fallback as a finished, verified project-wide fix.

The lesson for me was to keep the boundaries straight. The site source, Node runtime, native dependency, CPU feature set, and deployment runner are related, but they are not the same thing. A build can work in one environment and fail in another without either result being imaginary.

I started with a JavaScript update and ended up looking at an assembly instruction. That was not the afternoon I had planned, but it was a better answer than “the computer is old, I guess.”
