+++
draft = false
date = 2026-11-20T15:20:00-06:00
title = "The camera gets a practice run"
description = "Trying to read laundry timers locally started with a smaller problem: getting useful pictures and knowing what they actually show."
authors = ["Zack"]
categories = ["Projects"]
tags = ["automation", "computer-vision", "machine-learning", "homelab"]
disableComments = true
+++

*This is a snapshot of an experiment from November 2026, not a claim that a local timer reader is finished or that the existing laundry automation has been replaced.*

I wanted to know how much time was left on the washer and dryer without having to go look at them. I already had a camera pointed at the machines and an existing laundry workflow, so my question was whether I could build a small, specialized model to read the displays. Ideally it would run on a CPU instead of making a cloud vision request every time I wanted a number.

That sounds like a machine-learning project. It may become one. The first useful work, though, was a little less exciting: get an actual picture, figure out what it showed, and stop assuming that a plausible answer was the right answer.

## First, find the camera I already have

The existing setup could provide a still frame. It took a wrong turn to find it: the first check looked on the wrong machine and concluded that the snapshot helper was not running. It was running elsewhere. Once we checked the right place, we could capture an image without changing the existing workflow.

That distinction mattered because I did not need to build a new camera service just to begin the experiment. I needed to use the one already doing the job. A missing process in the place I happened to look was not proof that the process did not exist. It was proof that I had looked in one place.

I also asked whether capturing pictures would use AI tokens. The capture and the interpretation are separate steps. The helper grabs a frame from the camera stream; taking that frame does not itself require a vision-model request. Having a hosted model inspect an image is a different operation, with model-resource use and potential charges. A future local reader could avoid cloud vision charges, but it would still use local compute and would still have to be accurate enough to be useful.

![Conceptual sequence: a camera frame is rotated and cropped, then checked against a human label before evaluating a possible reader. The last step, automation, is separated by an untested decision gate.](/images/posts/laundry-timer/practice-run.svg)

*The experiment is about the steps before an automation can trust a reading. The diagram is conceptual, not a picture of the room or a deployed pipeline.*

## A picture is not a reading

The first image showed dark displays. There was a suggestion that the camera and display refresh rates might be interacting. That was possible in the abstract, but it was not what the picture proved. Both machines had finished by the time the image was captured. The blank displays were an off-state example, not evidence of a refresh problem.

That was an easy assumption to make: if I believe the machines are running, a dark display looks like a camera problem. But the important bit of context was outside the image. The correct explanation came from checking the actual state of the machines, not from making a more elaborate guess about the camera.

I started fresh loads and captured another frame. This time both displays were lit, but the digits occupied a small part of the image. We rotated and cropped the camera view to look more closely. The first attempted readings were wrong: the guesses were 1:14 and 66, and I corrected them to 1:11 and 39 minutes. Those are my labels from the experiment, not numbers that are necessarily clear in the crops below.

![A tightly cropped, pixelated timer display with bright, indistinct segments.](/images/posts/laundry-timer/timer-left.png)

*An actual display crop from the reference frame. The digits are difficult to make out at this resolution.*

![A second tightly cropped timer display with bright, blurred segments.](/images/posts/laundry-timer/timer-right.png)

*The other display from that frame. The bright segments and limited detail make this one difficult to read too.*

That was a useful little reality check. Rotation can correct orientation, and cropping makes the relevant part easier to inspect. Neither operation can manufacture detail that was not captured, and neither proves that a reading is correct. The correction is a label for one experiment, not an accuracy score and not proof that the reader is ready to drive an automation.

It also changed what I wanted to learn first. Before comparing clever algorithms, I need to know whether the displays are consistently readable in the source images. A reader can only work with the evidence it gets. If a digit is ambiguous to a person looking at a crop, a confident answer from a model deserves more skepticism, not less.

## The boring part is the dataset

One active picture and one off picture are a start, but they are not enough to tell me whether a reader will work. A timer changes over a cycle. Different digits appear, the display can be blank, and the picture can look different with lighting or camera changes. A model trained or judged on one convenient frame could be very confident about the wrong thing.

I asked for pictures every three minutes for the next hour to collect examples as the numbers changed. We set up a bounded capture run using the existing snapshot helper. The script checks that a response is a valid JPEG before saving it and has a deadline: I wanted a small collection for an experiment, not an open-ended camera archive. The local collection included the two reference images and frames saved during the run.

A valid JPEG is a useful first check, but it only says that the response can be recognized as an image file. It does not say that the displays are lit, the digits are legible, or the image belongs to the state I thought it did. Those are separate checks. The off-state picture had already taught me why that distinction matters.

The scheduled captures in the saved log landed about four minutes apart, even though I had asked for three. That is worth keeping in the story. A requested interval and an observed interval are not the same evidence, and a folder full of pictures does not prove that a scheduler hit the timing I asked for. I cannot use the requested cadence as a substitute for the actual capture times.

On November 17, we reviewed the 16 captured frames for readability alongside the two reference images. The review found that glare made some readings uncertain, while the later grayscale frames appeared clearer. It also caught an orientation mistake: a crop previously described as upright had the appliance panels upside down. This was a readability review, not a complete set of reliable labels or a measurement of a reader’s accuracy.

The frames still need careful labels. A timestamp tells me when an image was saved, not automatically what either timer said. Counting down from the one corrected frame would be a tempting shortcut, but the machines might not behave exactly as that assumption requires, and an image can be unreadable. I would rather mark an uncertain example as uncertain than invent an answer and teach a future reader that the invention was ground truth.

There is another trap in the collection: consecutive frames from the same run are related. If I tune a reader on most of those pictures and test it on the frame right next door, a good result might mostly show that the camera and lighting barely changed. A more meaningful evaluation would hold out a separate run or changed conditions, while keeping the labeled examples used for tuning apart from the ones used for the final check. That is a plan for an evaluation, not a test I have completed.

The two display-only crops above are from the actual reference frame; the full camera images and room remain private. The diagram uses generic boxes, and I have left camera connection details out of the post.

## A small model is one option, not the requirement

My original question was about building a model, and I still like the idea of learning how to train a small one for this specific task. But a fixed camera looking at fixed displays gives me another option: crop each display and test whether ordinary image processing can identify the lit segments. If that works reliably enough, I might not need a trained model for the reading step at all.

The simple approach would start with the location of each display in the upright image, then examine the regions where segments should appear. It would have to deal with the fact that two displays can have different layouts and that a position chosen today might be wrong if the camera moves. A brightness threshold that looks perfect in one frame could fail under glare or different room lighting. I have not implemented or measured this approach; it is a candidate to test, not a result.

A small classifier might be more flexible under some conditions, but it needs representative labels and its own evaluation. It could also learn the wrong shortcut if all the examples come from one uninterrupted session. Comparing the two approaches on the same held-out examples would tell me more than comparing a polished demonstration of one with an imagined version of the other.

For either approach I would record more than the number of correct digits. Reading a whole timer incorrectly can be more consequential than one isolated digit error, and a reader that rejects every difficult image is not necessarily useful just because its accepted answers look good. I would want to know which full readings were correct, which were wrong, and how often the reader declined to answer, broken out by the conditions represented in the test. No such measurements exist for this experiment yet.

## A number is not a decision

Recognizing a number and deciding what to do with it are different jobs. A blank display, an unreadable frame, and a real zero are not necessarily the same state. If the eventual reader cannot tell, I want it to be allowed to say it does not know instead of quietly turning uncertainty into a finished-cycle event.

That matters even for a low-stakes laundry reminder. A false finished reading can send me to a machine that is still running; a missed reading can mean no reminder at all. The right failure behavior depends on the workflow, but silently treating a bad picture as a good zero hides the very information needed to make that choice.

I would want to compare several frames and check whether readings make sense over time before letting a result affect the existing automation. That is a design direction, not something I have tested or deployed. A second frame can help, but repetition alone would not prove a reading is correct if the same visual problem appears in every frame. Even a plausible countdown could be wrong consistently.

## Where I left it

At the end of this November experiment, I had a way to collect local frames and a small set of examples, including an off state and an active frame whose initially guessed readings I corrected. We had also reviewed the collection for readability, with some readings still uncertain. I did not have a trained CPU reader, a measured accuracy rate, or a replacement for the existing workflow. This is a historical snapshot; I have not checked the live camera or claimed what the system does now.

The next useful step would be to develop trustworthy labels for the collection, try a simple crop-and-read approach against examples it has not been tuned on, and see where it fails. If a small model makes more sense after that, the pictures and the failures can help explain what it needs to learn.

I started by asking how to build a model. The camera reminded me that the first job is knowing what the picture actually says.
