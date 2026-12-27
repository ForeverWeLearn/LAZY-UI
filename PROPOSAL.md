# LOWKEY UI

_Lowkey 5000 LOC Rust GUI library_

LOWKEY UI born to set the end of user interface. From the begin of time, human have invented UI to make themself distressed: "How to center a div?" - A random web dev, "Glassmorphism is the future!" - Said, an unknown Apple's UI designer, "Increase background blur radius...", "Why is z-index: 99999 not working?", "Dark mode is just inverting the colors.", "Flat design is dead. Just use skeuomorphism."... We are going to extinction soon.

Enough! I have enough of this. You have enough of this. This need to be set an end. Huh? You don't agree with me? You still happy with creating fancy coolly UI? It's fine, we all have our own opinion about how UI should be.

To be honest, I AM A MINIMALIST. I believe minimalism is the answer for all of this pain. I believe UI should be minimal, both in the dev side and user side. Trying to be minimal is trying to focus on what matter, what UI born to be: to get user input and display output. Although, I am just a zen z newly come to Rust, I have no right to say. I still say ┏ (゜ω゜)=👉 _**Rust (and UI in general) need an FINAL BOSS GUI library to solve once and forever our dilemma named "UI"!**_

Actually, I yapping and being too optimistic (_arrogant!_ lol ┗|｀O′|┛). But hear me, I have a direction!

&nbsp;

## 🤔?

**Why? Why you? Why this project?**

_Honestly, I don't care that much about "methodology", about explaining detail for other guys (if any) who randomly visit my project. I am a craft man, not an innovator. I have an idea about a so cool GUI library, I make it._

&nbsp;

**Why Rust?**

_Because Rust is hyping all those days, I think I can take advantage from it to farm aura 🔥_

&nbsp;

**Why a new GUI library? We already have `egui`, `Iced`, `GPUI`...**

_None of them are committed v1.0.0. Rust community seem to consist of all cautious guys huh ＼（〇_ｏ）／. I known pre 1.0 isn't that dangerous but I also want the simplicity. How large these libraries will be when they commit v1?_

&nbsp;

**Why 5000 LOC?**

_(>'-'<) Many "2000 LOC" project I admired have inspired me a lot. Though, by my best estimation, to making a FINAL BOSS KILLER OMEGA SUPERSTAR library that commit v1, 2000 LOC seem too hard core. 5000 may be ok._

&nbsp;

**What's problem to solve?**

I believe Rust GUI (and UI in general) have many annoying problems, and I also believe all that problems is just another side of the only one root problem: complexity in both quantity and quality.

Too many styling options -> quantity complex ㄟ( ▔, ▔ )ㄏ

Too powerful layout system or rendering engine -> quality complex ╮（╯＿╰）╭

Ambiguous problems, right? I will try to cut it out later.

&nbsp;

**How is it look like?**

It will be the first Rust GUI library ☝️ which:

- Commit v1
- Minimal codebase: 5000 LOC
- There is only one way to do things
- Not much freedom, but also not too restrictive
- Have it own design methodology

👍 Pros:

- Never wonder "how to" because there is only one straightforward way to do
- Focus more on interaction than appearance.

👎 Cons:

- Not much powerful: it isn't crazy as 1/10 CSS
- Must compromise with limited design choices

&nbsp;

## ✍️!

Lazy-first + Cut the scope + Rethinking + Add some quote to make the decision seem legit (ʘ ͜ʖ ʘ)

This will be how I propose design decisions.

&nbsp;

### **1. Lowkey UI Library**

Obviously, 5000 LOC can't become a serious UI library. Its scope needed to be clarified.

💎 Included:

- Layout & Rendering
- IME
- a11y
- Basic widgets

💔 Not Included:

- i18n
- Threading
- Advanced widgets
- Networking, Database, Tooling...

> [!NOTE]
> _**"Just a lowkey UI library"**_

&nbsp;

### **2. ELM Architecture**

For suck a 5000 LOC GUI library, applications created with it would also be relatively small. By the way, I want this library to be easy to use. I also personally like `Iced`.

ELM is a reasonable choice.

Furthermore:

- Immediate-mode is a bit unfamiliar with most web dev. And waste CPU compute.
- Retained-mode: I hate state.

Build small application + Easy to use -> ELM 🔥

> [!NOTE]
> _**"ELM Architecture is perfectly fine for small apps."**_

&nbsp;

### **3. Trusted Crates**

There're some big boys I trust: `winit` + `wgpu` + `cosmic-text` + `tiny-skia`

- `winit` provide great abstraction for manage window
- `wgpu` give me superpower of GPU rendering, fallback to `tiny-skia` in case GPU is not available
- `cosmic-text`: "Don't ever mess with text layout!"

For sure there are other options, more lightweight, and hand-on like `miniquad`, `skrifa`,... But to be honest, I am lazy.

👍 Pros:

- Can be trusted 🥰
- Fast development

👎 Cons:

- Overpowered
- Larger binary

Anyway...

> [!NOTE]
> _**"Build house with strong bricks and pay for the debt."**_

&nbsp;

### **4. Layout and Aesthetic**

**4.1. No Margin**

Simple box model:

```
OUTLINE + [BORDER + PADDING + CONTENT]
```

Margin is just padding but for outside, huh (⊙_⊙)？ If so, it's ok to remove it, right?

Margin make solving layout a bit more complex. And one more aspect to care along with padding, border.

> [!NOTE]
> _**"Margin is unnecessary!"**_

&nbsp;

**4.2. Uniform Everything**

**Padding** are the same all sides. No `padding-inline` or `padding-top`...

The same for **border**, **outline**, **gap** and everything else if I miss listing.

Just think about it. The application would look more symmetric, balanced and may be a bit more boring. But it will eliminate many type of questions about alignment!

👍 Pros: Easier to make decision. _"This button obviously should be `p-2`"_

👎 Cons: You can't set wider horizontal padding `px-3` anymore 🫠

> [!NOTE]
> _**"All path lead me to you!"**_

&nbsp;

**4.3. No Rounded Corners**

I find it really annoying to use rounded corners (˘･_･˘)

Once you set corner radius for one element, you suddenly have to care for entire application too. Nah, I refuse to use this invention.

| Rounded corners ▢    | Squared corners ◻     |
| -------------------- | --------------------- |
| Look friendly 🥰     | Feel the authority 😎 |
| Hard to get right 😿 | Always get right 😻   |

Some people may feel squared corners too dangerous ㄟ( ▔, ▔ )ㄏ

It's also loss of variation. Rounded corners may have tier small, medium, large, or full rounded. Squared is squared only. It's both a pros and cons.

By the way...

> [!NOTE]
> _**Squared corners for the realm of minimalism!**_

&nbsp;

_... more to yap (づ￣ 3￣)づ_
