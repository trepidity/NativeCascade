# Contributing to NativeCascade

NativeCascade is exploring how to compile HTML and CSS into native application interfaces. The project is at the design stage. There is no compiler to install or build yet, and the first target language and operating systems are still open.

The most useful contribution right now is a small example of an interface you would want to build and a clear description of how it should behave. Brainstorming, design discussions and adversarial input are all welcome.

## Propose an idea

Brainstorming, design ideas and adversarial pushback belong in [GitHub Discussions](https://github.com/trepidity/NativeCascade/discussions). [Search the discussions](https://github.com/trepidity/NativeCascade/discussions) for related examples. Add a specific case to an existing discussion or [start a new discussion](https://github.com/trepidity/NativeCascade/discussions/new) if the idea is new. Issues remain available for concrete work that needs tracking.

Adversarial input is welcome. If you think an idea will not hold up, say why. Counterexamples, failure modes and comparisons with existing approaches help the project find weak assumptions while they are still easy to change.

A useful report answers three questions.

1. What should a person be able to do with the interface?
2. What is the smallest HTML and CSS example that illustrates the idea?
3. What changes while the app runs, and what should stay the same?

For example, consider a download list where the filename, progress bar and Pause button share a row. When the window narrows, the bar should move below the other controls. If the user was focused on Pause before resizing, keyboard focus should stay there. That last detail tells us something a screenshot alone cannot.

If the behavior depends on a platform, font size, input method or assistive technology, include that context. Use sample data and remove any credentials or personal information before posting.

## Submit a pull request

1. Read the [project index](docs/domains/project/README.md) for the current proposals and decisions. A proposed record is open for discussion.
2. Fork the repository and start a branch from the latest `main`.
3. Make a focused change. Corrections, clearer examples and explanations of tradeoffs are useful at this stage. For a new platform, dependency or public interface, describe the choice in a discussion so the project owner can weigh the alternatives.
4. Preview changed Markdown, follow its links and run `git diff --check` before committing. If you change a record, update its entry in the relevant [domain index](docs/domains/README.md).
5. Open a pull request against `trepidity/NativeCascade` on `main`. Explain the problem, what changed, how you checked it and anything you could not verify. Link related discussions or issues when available.

## Describe what you verified

For documentation, say which examples and links you checked. If you tried an idea in a separate prototype, identify the platform and distinguish observed behavior from expected behavior. NativeCascade has no build command or automated test suite at this stage.
