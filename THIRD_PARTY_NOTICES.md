# Third-party notices

jor-stack copies skill text from other MIT-licensed projects. Each notice below has the source, the commit of that project's license file, the jor skills that use it, and the full license text fetched from GitHub.

Skills written here (`jor-get-ready`, `jor-implement`, `jor-writing-for-agents`, `jor-peer-review`, `jor-dr-stack`, `jor-restate`, `jor-browser-review`, `jor-study-studio`, `jor-generative-ui`, and the `jor-mode` router text) are covered by the repository [LICENSE](LICENSE). `jor-mode`'s layout follows mattpocock/skills, so that project is listed too.

Keep this file and `LICENSE` with redistributed copies. When distributing individual adapted skills, include the applicable upstream license notice with them.

## External runtime dependency

`mcp.json` refers to [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp), licensed under [Apache-2.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/LICENSE). Its implementation is downloaded by npx, not copied into this repository or relicensed by jor-stack. Its own distribution carries its license and dependency notices.

## mattpocock/skills

- Source: [mattpocock/skills LICENSE](https://github.com/mattpocock/skills/blob/2817544484ea89558aabd8a0360e042888fad713/LICENSE)
- License commit: `2817544484ea89558aabd8a0360e042888fad713` (2026-03-13, "Added MIT license")
- Copyright: Matt Pocock
- Used by: `jor-grill-me`, `jor-to-spec`, `jor-to-tickets`, `jor-tdd`, `jor-bugfix`, `jor-design`, `jor-review`, `jor-pr` (the pr skill; the Summary visuals are HumanLayer, below), `jor-prototype`, `jor-retro`, `jor-handoff`, and `jor-mode` (layout only)

```
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## cursor/plugins pstack

- Source: [cursor/plugins pstack/LICENSE](https://github.com/cursor/plugins/blob/24bd6eb895d63a6e76fabfea2cb344384d177d79/pstack/LICENSE)
- License commit: `24bd6eb895d63a6e76fabfea2cb344384d177d79` (2026-05-23, "Add pstack plugin")
- Copyright: Lauren Tan
- Used by: `jor-domain`, `jor-reframe`, `jor-teach`, `jor-verify`, `jor-verify-maintain`

```
MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## humanlayer/skills

- Source: [humanlayer/skills LICENSE](https://github.com/humanlayer/skills/blob/11f2be0d3002138fa6335fc568ee868f2bde2e64/LICENSE)
- License commit: `11f2be0d3002138fa6335fc568ee868f2bde2e64` (2026-03-18, "initial commit: improve-claude-md skill")
- Copyright: HumanLayer
- Used by: `jor-pr` (Summary visuals copied from [show-me](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md); see `skills/jor-pr/CREDITS.md`)

```
MIT License

Copyright (c) 2026 HumanLayer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
