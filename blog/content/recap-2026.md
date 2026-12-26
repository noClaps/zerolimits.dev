---
title: Recap - 2026
date: 2026-12-26
---

[Last year's Recap](/blog/recap-2025)

Happy Christmas! It's kinda crazy to me that the last Recap I wrote was exactly one year ago.

2026 was a rollercoaster for just about everyone, I think. I finally graduated from university back in July and have been trying to find a job ever since. However, all that free time has allowed me to work on a bunch of things, including larger and more detailed posts, and bigger projects. I'll talk about all that stuff in this post.

## Hardware

I've still got my MacBook Air M2, now with the latest and greatest improvements from macOS 27! I really liked this update, to be honest; it fixed a lot of the issues I was facing in macOS 26. It's still as Liquid Glass as ever, which I'm pretty neutral towards, but the UI tweaks they did (like the new sidebar) make it look better than it did before. The performance improvements have been amazing, and everything feels much smoother and more fluid now. One thing is that I guess I haven't been taking care of my Mac's battery well enough, because I got the service recommended warning for the battery since its health dropped below 80%. I don't live in the country where I bought this laptop anymore, and my AppleCare ran out anyway, so I don't know if its worth it to get this repaired now. After the warning popped up, I looked up how to take better care of my Mac's battery so it doesn't get worse, and one of the things I learned is that it's actually better to leave it plugged in since it'll just directly take power from the adapter instead of slightly draining and refilling the battery every time. Since I started doing that, the battery health has not dropped below 79%, so I'm pretty happy with that.

I switched from a Google Pixel 6a to an iPhone 11 Pro Max back in January. Although it's technically a downgrade, I've been much happier with it compared to the Pixel. I was pretty surprised that it was supported by iOS 27, and that update improved the performance and experience of using this phone a lot. There's still a lot of things Android does far better than iOS, like notification management and the keyboard, but the overall walled garden benefits of Apple's ecosystem have been quite nice. Maybe this makes people think I'm an Apple fanboy or something, but at the end of the day I'm just trying to get work done, and this is what works for me. If someday it doesn't work, I'll figure something else out but for now I'm pretty happy with my setup.

My headphones are still the Sony WH-1000XM4s, though I've been using them considerably less nowadays. Despite all my praise for the Apple ecosystem, I don't think I'll be switching to AirPods anytime soon, my next pair will also probably be Sony headphones, most likely the XM7s. I just like Sony's hardware design and sound quality a lot more for headphones.

## Software

I didn't really do any photo editing this year, and I only uploaded one photo to [Aperturic Focus](https://zerolimits.dev/gallery/) throughout all of 2026. I guess I didn't really travel anywhere picturesque, so there weren't very many pictures to take. Plus, my iPhone was a pretty serious downgrade in photo quality compared to the Pixel, so the few photos I did take didn't come out very appealing to me anyway. Maybe when I get a new phone and move to wherever I go next I'll be more inspired to take more photos.

For my editor, I switched between Zed and Neovim a bunch throughout the year, mostly with the default theme on both. However, in December I decided to try making (vibe-coding) my own editor instead. Just before I started writing this post I deleted Zed and switched to [Pluto](https://github.com/noClaps/pluto). It's built exactly how I want it, with all the features I want and none of the ones I don't. Here's me writing this very post in it:

![A screenshot of me writing this post in Pluto.](./assets/recap-2026/pluto-2026.png)

Given this is kind of an "internal" project, I don't really have much else to say about it. If you're interested in what decisions were made and why, most of those are documented in the repo. While the LLM wrote the code for it, I was the one designing and making decisions throughout. I've already asked for a bunch of changes while in the process of writing this post and I'll likely ask for more as I continue doing more stuff with it.

I changed browsers again this year, this time to Safari. It's built-in on both macOS and iOS, and plenty fast and rapidly improving thanks to the incredible WebKit team. The sync between my devices is also really nice, and the integration with Apple Passwords is a nice plus too. I haven't really had a reason to switch to any other browser since, though I did try out Ladybird when it released in alpha a couple months ago, and even submitted a bug report related to math rendering! I like that these new up-and-coming browsers are innovating and offering much-needed competition to the existing browser giants. The hype around vertical tabs that Arc brought has led to every major browser (including Safari now!) adding some form of vertical tabs natively. I'm excited to see what other developments we'll end up seeing in the future.

As you can see from my Pluto link, I ended up moving back to GitHub. Codeberg has really nice UX, but their rules about hosting LLM-assisted and vibe-coded projects kinda muddied the lines for me about which projects I was allowed to host and which ones weren't allowed. For a while, I tried maintaining both accounts, with my handwritten code on Codeberg and vibe-coded stuff on GitHub, but that became tedious to maintain and as I started using LLMs for suggestions and finding optimisations and bugs, it became even harder to separate what was supposed to go where. The final nail in the coffin was the various outages and downtime Codeberg started having, supposedly because of pro-AI people DDoSing them, inadvertently proving Codeberg's point. I feel bad that this is what Codeberg is having to deal with, but I needed to get work done and GitHub was just more reliable, so I switched back.

### Languages

Most of my coding this year happened in Rust, though I went back to Python to write basic scripts, like [serve](https://github.com/noClaps/serve) or [Cite](https://github.com/noClaps/cite), or even the build script for this and other sites I made. I still wouldn't like to write big projects in Python, but I have to admit it's a great scripting language. I didn't really use many other languages for projects because I didn't really feel the need to, these two covered just about everything I worked on this year.

I also [vibe-coded a compiler](https://github.com/noClaps/ncc) for NC and developed the [specification](https://nc.zerolimits.dev) for it a bunch more. It doesn't have a standard library or anything yet because that's something I want to build myself rather than handing it off to an LLM. A bunch of things also came up while the LLM was building the compiler that were missing in the specification, so I need to document those, plus some other ideas I'd like to try out. It's not anywhere near production-ready or even at an alpha stage yet, but it's a lot closer than it was last year so I'm pretty pleased with that.

Finally, my language of choice for [Advent of Code](https://adventofcode.com) this year was [Goose](https://aardappel.github.io/goose/). It's a very interesting language with a some unique features, like zero heap allocations, that made it quite fun to work with, but also a bit difficult at times to solve the problem of the day. I actually started out trying to use [Gleam](https://gleam.run), but I gave up pretty quickly because I realised that functional programming just isn't for me. I'm just too used to more procedural languages like C, Go and Rust, I guess. I only ended up completing up to day 8 because after that the problems just got too hard for me to do while also learning a new language, but it was a very fun experience and I'm definitely going to do it again next year with another new language.

### LLM usage

As I stated in my [LLMs are different now](/blog/llms-are-different-now) post, I think LLMs have gotten to a point where I think I can use them to build the things I don't want to build myself. One of the things I really don't like working on is native GUI apps, because I find the GUI frameworks and libraries quite confusing and annoying to work with, especially compared to how easy things are to build on the web with HTML, CSS and JS, but I also don't like Electron or Tauri. So I'm pretty happy to hand off making GUI apps, like Pluto, to an LLM, and just judging and improving upon the actual experience of using them.

My view on LLMs shifted pretty drastically when GPT-6 Sol released, because that was the first time I saw a model that I thought was genuinely good and capable of building real projects. Claude Opus 5.5 was a big shift as well, and it's all been improving since.

When Google launched Gemini 4 Neon, I switched to that as well and I realised how much of a difference the harness around the LLM makes. Before that I'd been used to Codex and Claude Code, which made it really surprising just how bad Google's Antigravity was. I could tell that Gemini was just as capable as the others from its outputs, but Codex and Claude Code got a lot of other details right about how to make a good harness, like `/goal` actually re-prompting the LLM if it didn't meet the goal properly, which Antigravity didn't seem to have. Stuff like that was holding Gemini back and making it worse than it should have been, and unable to build the things I wanted it to make.

I tried to get Gemini to build Pluto a bunch of times, for example, and it was awful every time, and not anywhere close to what I wanted it to be. So when Claude Opus 5.6 launched, I switched to that pretty much immediately, even before my Google AI Pro subscription ran out, and it was a huge improvement. My Google AI sub expires in early January, so I guess at least I can enjoy YouTube Premium for a few more days?

I made a prediction in that post that LLMs will get more token-efficient as time goes on, and so far that seems to be holding true with the releases of GPT 6.3 Astra and Opus 5.6. Maybe 2027 will be the year of the local LLM!

## Life

Like I said at the beginning, I graduated from university this year, and job hunting has been kind of difficult and annoying. Everyone I've talked to tells me that I'm doing everything right and I just need to keep applying, but I don't get any responses and I don't understand why. I don't really have a choice but to keep trying, I guess, but the longer I go without a job the more difficult it's going to be to get one. Hopefully next year gets me better luck.

I've written a few more math-y posts this year too, like [A beginner's guide to Quantum Information](/blog/quantum-information) and [Infinities are weird and fun](/blog/infinities-are-weird-and-fun), and I have another one in progress right now that looks like it'll either be the last post of 2026 or the first post of 2027, depending on when I can get it done. I've also read a bunch online about various different math topics, and there's so much I don't know about because I've either forgotten or never learned it, but that just encourages me to learn more about those things, and maybe write about them too!

## The future

I guess my main plan for 2027 right now is to keep looking for a job, keep learning and keep building cool and interesting things. LLMs have allowed me to experiment much faster than I would have before, and go much further than I could on my own, at least in programming. I still do all my research and writing on my own, because I enjoy doing that, and I wouldn't want to hand that over to a machine. Some specific things I'd like to explore:

- I want to learn information theory. I learned a bit in 3rd year at uni, but I didn't understand a lot of it and I didn't have time to go very in depth due to exams and other classes. I have a lot more time and resources available to me now, so I can try to learn and understand it properly now.
- I want to continue working on NC. The language design is mostly complete, but there's still more changes I want to make based on what I've learned from using other languages, and things I've changed my mind about. I don't know how much I'll be able to complete in 2027, but hopefully it'll at least be at an alpha stage.

## Conclusion

2026 was a rollercoaster, and I imagine 2027 will be too. Hopefully things go my way soon, but I guess I'll just have to keep trying no matter what.

Anyway, that's all I've got for now. Happy holidays, and seeya next year!
