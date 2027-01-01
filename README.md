<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/terminal-phone.svg">
  <img alt="The agent says it's done. I check. A terminal split in two: on the left an AI agent edits a failing login test and reports that all tests pass. On the right the checker shows it only removed the check, the bug is still there, and the run is marked caught." src="assets/terminal.svg" width="100%">
</picture>
</p>

I'm Ruturaj Solanki, an AI evaluation engineer. I design benchmarks, verifiers and LLM judges for AI agents, and test each one for ways it could be cheated before it is used. My background is in security engineering.

### `~/work`

- Lead a quality team for a multi-agent AI benchmark, from task design to final review.
- Diagnosed a production LLM judge failure that affected 73 scoring components, and delivered a new judge standard with retries and fallback across model providers.
- Founder of [Denkminds](https://www.denkminds.tech), which builds evaluation and training data for AI agents.

### `~/open-source`

| Pull request | What it fixes | Status |
| :-- | :-- | :-- |
| [mutmut #746](https://github.com/boxed/mutmut/pull/746) | Ignored files were reported as changed when a project sat in a subfolder | **Merged** |
| [mutmut #747](https://github.com/boxed/mutmut/pull/747) | `mutmut results --all` stopped with an error | **Merged** |
| [kitty #11290](https://github.com/kovidgoyal/kitty/pull/11290) | A removed environment variable came back with a wrong value when a session was saved and loaded | **Merged** |
| [calibre #3725](https://github.com/kovidgoyal/calibre/pull/3725) | Paragraphs in the description of an FB2 book were joined together | **Merged** |
| [nnn #2203](https://github.com/jarun/nnn/pull/2203) | Editing the selection could cut the last path short and select a different file | **Merged** |
| [tmux #6103](https://github.com/tmux/tmux/pull/6103) | Settings and key bindings with a quote and a backslash changed when saved and loaded | **Accepted** |
| [tmux #6105](https://github.com/tmux/tmux/pull/6105) | Key bindings that type a semicolon were lost when saved and loaded | **Accepted** |
| [scrcpy #7292](https://github.com/Genymobile/scrcpy/pull/7292) | The phone could miss a mouse release and stay pressed after a drag | Open |
| [Valkey #6243](https://github.com/valkey-io/valkey/pull/6243) | A huge key count overflowed in `LMPOP`, `ZMPOP` and related commands | Open |
| [isort #2939](https://github.com/PyCQA/isort/pull/2939) | A second run could spread a `noqa` comment to an import it was not written for | Open |
| [Pygments #3867](https://github.com/pygments/pygments/pull/3867) | C and C++ class names after `alignas` and `__attribute__` were missed | Open |
| [Jarvis #80](https://github.com/adewaskar/jarvis/pull/80) | In read-only mode, a search could show what is inside `.env` and key files | Open |
| [Valkey #6244](https://github.com/valkey-io/valkey/pull/6244) | A docs example for `HSETEX` returned an error | Open |

As of 2 January 2027, five are merged, two are accepted and six are open. tmux applies accepted fixes through OpenBSD, so GitHub shows them as closed.

### `~/projects`

- **[AgentForge](https://github.com/ruturajsolanki/AgentForge)** is the best place to start. It plans a request, assigns it to a team of AI agents that write the code, and shows a live preview. Built with Python and TypeScript.
- **[MicroLLM](https://github.com/ruturajsolanki/Micro_LLMs)** runs a language model on an Android phone, with no server. Built with Flutter, llama.cpp and whisper.cpp.

Most of my evaluation work is confidential client work, so this page covers only what I can share.

### `~/contact`

For benchmark design or evaluation audits, see [my background and contact details](https://www.denkminds.tech/founder).

<!-- Last reviewed 2027-01-02 by Ruturaj. Review again when a pull request above is merged or closed, a role changes, or a new project ships. -->
