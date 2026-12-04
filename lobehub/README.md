# lobehub (patched)

Image: https://quay.io/unixfox/lobehub

The latest stable [LobeHub](https://github.com/lobehub/lobehub) release
(canary tags are skipped) with the patches in [`patches/`](patches) applied.
Built for `linux/amd64` and `linux/arm64` by
[`docker-build-lobehub.yml`](../.github/workflows/docker-build-lobehub.yml),
which [`check-docker-updates.yml`](../.github/workflows/check-docker-updates.yml)
triggers when a new stable release is tagged.

Tags: `latest`, `<release>` (e.g. `v2.2.18`) and `<release>-<YYYYMMDD>`.

## Why

The native LobeHub apps (Android / iOS) stream `/webapi/chat` without tool
definitions and have no tool loop of their own, so an agent's MCP tools
silently disappear on mobile: the model says it has no tools.
Upstream issue: https://github.com/lobehub/lobehub/issues/19017.

The patches make the server run the agent's tools itself for those requests.
No app change is needed.

## What changes

Only native mobile conversation turns are affected. The server recognizes one
by its `LobeHub-Mobile/...` user agent plus the `X-lobe-trace` header the apps
already send: `sessionId` is the agent id, `topicId` is the topic, and
`traceName` is `Conversation`. Topic-title generation and every web / desktop
request stay plain completions.

For such a turn the server:

1. checks that the topic belongs to the caller and to that agent;
2. resolves the agent's enabled tools with the regular discovery, keeping
   only those a request can run: MCP connectors, LobeHub Skills and Composio;
3. runs model → tool → model on the server, for up to 10 model calls;
4. streams back one ordinary answer: tool calls never reach the app, and
   usage is summed over all steps.

The app still saves the final answer itself, so there are no duplicate
messages.

Limits:

- Built-in tools (web search, memory, sub-agents, device tools) are not
  offered.
- Tool calls and results are not saved, so later turns only see the final
  answer text.
- A call that would need approval is refused (the model is told why), never
  auto-approved. The user's approval mode and allow-list apply.
- An agent in chat mode gets no tools, same as on the web.
- If anything fails during setup, the request falls back to the plain
  completion.

## Patches

Apply in order with `git am patches/*.patch`; each builds on the previous.

| Patch | Content |
| ----- | ------- |
| `0001` | Resolve the agent's server-executable tools for a plain completion (`aiAgent/pipeline/chatCompletionToolSet.ts`) |
| `0002` | Server-side model → tool → model loop that streams one ordinary completion (`nativeMobileChat/toolLoop.ts`) |
| `0003` | Refuse tool calls that would need human approval (`nativeMobileChat/toolCallPolicy.ts`) |
| `0004` | Detect native mobile conversation turns and run the loop with the agent's tools (`nativeMobileChat/target.ts`, `index.ts`) |
| `0005` | Route `/webapi/chat/[provider]` through it (`route.ts`) |

Each patch ships its tests. The change was checked end to end with the
unmodified Android app 1.0.22: an agent's MCP tool ran on the server and the
app showed its result.

## Updating the patches

When a new release no longer takes the patches, `git am` fails and no image is
pushed. To rebase them:

```bash
git clone https://github.com/lobehub/lobehub.git && cd lobehub
git checkout <new-release-tag>
git am /path/to/periodic-build-with-github-actions/lobehub/patches/*.patch
# on conflict: fix the files, `git add` them, then `git am --continue`
rm /path/to/periodic-build-with-github-actions/lobehub/patches/*.patch
git format-patch <new-release-tag>..HEAD -o /path/to/periodic-build-with-github-actions/lobehub/patches
```
