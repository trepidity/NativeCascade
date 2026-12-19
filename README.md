# NativeCascade

**Write HTML. Style with CSS. Compile to native.**

NativeCascade explores how a compiler could turn HTML and CSS into native application interfaces. Developers would describe controls in HTML, style them in CSS and connect them to application code. At build time, the compiler would turn the markup and styles into code and data for each supported operating system, so the application could draw the interface without a browser engine.

There is no code yet. The project is in open architectural brainstorming, and the target language, operating systems, supported HTML and CSS, and approach to bindings are all still open.

## Brainstorming, discussion and adversarial input

The most useful contribution right now is an argument. Brainstorming, design discussions and adversarial input are all welcome, and skeptics are especially welcome.

- Challenge the premise. Where would compiling HTML and CSS ahead of time break down?
- Poke holes in the details. Dynamic classes, pseudo-classes such as `:hover` and `:focus`, themes, inheritance, custom properties and container queries all depend on what happens while the app runs.
- Compare against existing approaches, including [Blitz](https://github.com/DioxusLabs/blitz) and [Dioxus](https://dioxuslabs.com/), [Slint](https://slint.dev/), [GPUI](https://www.gpui.rs/), [Xilem](https://github.com/linebender/xilem) and embedded WebViews. If one of them already solves the problem better, say so.

Bring counterexamples, failure modes and concrete interface cases. An argument for why an idea will not hold up is as valuable as a proposal.

Discuss ideas in [GitHub Discussions](https://github.com/trepidity/NativeCascade/discussions). [Contributing to NativeCascade](CONTRIBUTING.md) describes how to propose an example or submit a change.

## Learn more

- [Project wiki](https://github.com/trepidity/NativeCascade/wiki)
- [Project premise](https://github.com/trepidity/NativeCascade/wiki/Project-Premise)
- [Open questions](https://github.com/trepidity/NativeCascade/wiki/Open-Questions)
- [Discussions](https://github.com/trepidity/NativeCascade/discussions)
- [Contributing](CONTRIBUTING.md)
