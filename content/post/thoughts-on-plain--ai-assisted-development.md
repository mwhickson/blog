+++
date = '2026-11-15T14:41:00-04:00'
draft = false
title = 'Thoughts on PLAIN - AI Assisted Development'
+++

It has been awhile since I've posted!

I have not been idle though.

I have been experimenting with AI assisted development, or possibly more appropriately categorized -- [Human-Directed Agentic Engineering](https://github.com/gmkurtzer/hdae) -- though I'm light on "agentic" at present.

This has culminated in tackling a longstanding, wishlist programming project of mine -- a programming language.

In this case [PLAIN](https://github.com/mwhickson/plain) (Programming Language Allowing Implementation Neatly). PLAIN is a BASIC-like programming language (Visual Basic inspired) with some Go and Python (and a soupçon of functional programming) influence.

<!--more-->

This current run of AI-based development comes after some persuing of Randal Schwartz's [Synthetic Scars articles](https://dev.to/randalschwartz/series/44156).

The general gist of Randal's argument is that Agentic development (for various definitions of Agentic) fails for a variety of reasons, but most undeniable of these reasons is letting AI roam free range along the "Happy Path". That is to say, by failing to impose guidance in a very black and white way, with various robust means to enforce validation of successful results, the project is bound to veer into failure... or at least a world of hurt.

Now, I'm not going to pretend that I fully grasp everything Randal has to say, let alone follow the process he has established; however, I can see the truth of what he is saying.

My own experimentation with AI-based development could be summed up in the following general timeline:

- started with high hopes, and no direction -- "build me a thing"
- introduced pessimism, but short of frequent manual intervention and bargaining with/lawyering my AI partner into behaving, still hadn't established a process
- remaining pessimistic, introduced the use of harnesses, and enforcing the leveraging of platform relevant quality assurance tooling
- returned to a cautiously optimistic and directed approach involving careful tool selection and clearer goals

Now, in my case, a lack of desire to spend money on AI tooling limits my approach; however, I see a vast improvement in the quality and complexity of projects I can undertake with my new method.

I don't attribute my improved results solely to process, it's undeniable that AI offerings are far better than they were when I started; however, I'd like to think my own changes in approach from a procedural standpoint also contribute positively.

Projects like Dave Plummer's [TMOG](https://tmog.org/), [ArtCraft](https://getartcraft.com/)'s offerings and [ginux](https://github.com/gmkurtzer/ginux) opened my eyes to the possibilities of what a professional developer could accomplish with AI assistance.

To that end, I opted to go for something larger than a TODO List application, and smaller than... well... any of the projects I just listed.

I have a soft spot for the BASIC programming language, and a particularly pleasant implementation of BASIC known as Microsoft Visual Basic. So, I figured I'd see if I could build out a programming language "love letter" to BASIC.

PLAIN is that "love letter".

It's not done yet -- not by a long shot! However, it is so much further along than I could ever have imagined or hoped for!

---

Now, I'm going to give you a glimpse into how PLAIN came to be. This goes a reasonable way to covering my current approach to AI-based development, and maybe you'll see a hint or two of things you can leverage in your own projects.

*First, let me say... I wanted this to be a test of how far a knowledable human guide can take an essentially AI project. That means that I have essentially written none of the PLAIN language implementation. I drafted the initial prompt, and am working through a stress-test adventure game in PLAIN, but the code you see (and the documentation) has been AI generated. I have reviewed the source and documentation, and have a decent working knowledge of how it's all put together, but some of that came about through the review process and not because I have ever designed or built a programming language before.*

So, here's a quick run through my process:

- Set up expectations with my AI tooling -- no "one shots", nothing clever or longwinded, no emojis... that kind of thing
- Draft a specification, though as of late, I call it what it is -- a prompt (my wishlist of salient points defining the desired project outcome)
- Feed Gemini my prompt and get to it (prompt, review, test, iterate and refine)
- Eventually, there gets to be a tipping point where the source complexity makes prompting, coaching and keeping Gemini on track difficult, and so Copilot (via VS Code) enters the picture
- Continue evolving the project

That's it!

Now, there are a lot of details that go into the process, but I quickly found (based on some of the resources cited in this post) ways to avoid headaches. These are, in no particular order:

- pick a development stack with "batteries included", including feature-rich core libraries, simple build processes, testing support, good error reporting during compilation and run-time -- my current favourites are Go and Python
- get AI to produce not only code, but also documentation! That documentation makes keeping your AI tool on task, bridging AI tooling environments, and (of course) human review easier!
- get AI to produce tests to "lock in" successes
- use source control (e.g. Git) to REALLY "lock in" successes! (and to audit changes)
- supply contextual reference when troubleshooting a problem (source files, logs, output, etc.)-- sometimes your AI tooling remembers... sometimes it does not! It is not always immediately obvious which scenario is true.
- use AI tools to check each other -- just like you might get second opinions from people, or ask somebody else to look things over... have at least two strong AI tools in your toolbox

Those are the general guidelines I use to keep a project on track.

*Now, at this point, some of you astute readers might be noticing that I didn't mention local LLM tooling. You might wonder, since I am a proponent of local AI tools why I omitted them. It's simple. I don't have beefy enough hardware to have LLM tooling make a big difference in projects above a certain size. I could find spots where they could help, and would like to; however, taking some of the smaller specifications I have drafted for my latest projects resulted in my local LLM solutions just crashing out before producing any results. I hope that this will change (not because I get better hardware, but because tooling gets better), but until then...*

So, that's the bulk of what I wanted to talk about.

---

I do want to add in a note addressing any concerns that this is not "real" development.

To some degree, that is true.

Zed Shaw is on record as making the distinction between hand-written code vs human-guided AI-written code, and the role of the instigator (what a loaded word to use here!) as the difference between painters and photographers. That seems a reasonable analogy.

Randal Schwartz offers the quote (his own): 

> I didn't outsource the thinking—I outsourced the typing. It's my thoughts. Always.

That pretty much sums it up for me.

I've seen some of the entries for the [Higgsfield Global Film Festival](https://higgsfield.ai/contests/higgsfield-global-film-festival). I've also seen some folks playing around with AI video (Kling, Veo, Seedance, etc.). It's starkly (and painfully) clear when somebody has a background in film versus scenarios where the creator is quite obviously an untrained amateur. I believe software projects show similar patterns in skilled/trained vs untrained/amateur use.

Additionally, I would like to highlight that "it is what you make it". If you dump the code and run, the only potential value is the itch you scratched along the way. On the other hand, if you take the opportunity to review and learn during the process, it results in an asset that scratches your proverbial itch, but also enhances your own skillset too.

If I had set out to build PLAIN from what I knew and what I could put together, I can assure you that it would not exist.

I was generally aware of how lexers, parsers and compilers work. I knew about stack frames. I had no idea how they should all come together to create my BASIC + Go + Python hybrid. I certainly couldn't have put it together in a week of spare time.

I don't know where AI is taking us. I don't think anybody really does. Some will get it right using the lens of hindsight, but we're not there yet.

I think there are a multitude of legitimate concerns about AI, but I also acknowledge that, as they say, "You can't put the genie back in the bottle" -- and, let's be fair -- there are also legitimate benefits resulting from the use of AI.

There you have it!

Take from this what you will...
