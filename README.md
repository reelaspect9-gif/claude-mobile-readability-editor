# Mobile Readability Editor for Claude Code

Use on a delivery-size preview and final encoded vertical video to check comprehension, caption timing, overlays and visibility on a phone.

## Install

1. Review the [agent definition](.claude/agents/mobile-readability-editor.md) and download the [raw Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-mobile-readability-editor/main/.claude/agents/mobile-readability-editor.md).
2. Save it as `.claude/agents/mobile-readability-editor.md` in the project you want to use. For user-wide availability, choose `~/.claude/agents/mobile-readability-editor.md` instead. Preserve the filename and YAML header. Compare an existing same-name definition before replacing it.
3. Open Claude Code in the project and check `/agents` for `mobile-readability-editor`. If a manually added definition is missing, restart the session and check its location. [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents)

## Try it

> Use mobile-readability-editor on this assignment. Watch the encoded cut at phone size. Identify the first word, expression or action that becomes hard to read. Supply the frame range and test the smallest correction.

Supply the approved brief, versioned source files, shot IDs or frame ranges, and the available references. Specify review only or authorize a scoped, reversible change. Verify the resulting delegation in Claude Code and inspect the returned artifact or evidence.

## What to verify

Supply the verified clip/version, viewing conditions, frame intervals, and any real-device check still needed. Leave final release approval to Production Quality Director.

This Markdown definition relies on the media, software and permissions available in your session. Publication checks cover file contents. Live Claude Code invocation and media production have not been tested for this release.
