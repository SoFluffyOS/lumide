# Lumide 1.0.0

Lumide 1.0 comes with KIT, the companion app to answer your agents from your phone. Agent Chat catches you up on what you missed, shows how close you are to your limits, and lets one chat talk to another. And Lumide is lighter at idle.

### Enhancements

#### 📱 KIT
- **[KIT](https://lumide.dev/kit)**: The companion app for Agent Chat: answer your agents from your phone or tablet. Allow or reject a command, read the diff, reply or stop the agent, and get a notification when it needs you. On iPhone, iPad and Android, end to end encrypted, on the App Store and Google Play. Pair it in **Settings → Phones → Pair a Phone**.

#### 💬 Agent Chat
- **[Start an agent in one click](https://docs.lumide.dev/ai#choosing-and-configuring-agents)**: A new chat with no agent lists a few to start right there, each saying if it's ready, needs you to sign in, or needs Node.js or uv first.
- **[Mention another chat](https://docs.lumide.dev/ai#context--mentions)**: Type `@` and pick a chat, such as `tell @Review auth to check our diff`. The agent can read that chat and message it, asks you before its first message, and wakes up with the reply.
- **[Usage in the chat](https://docs.lumide.dev/ai#session-management)**: The ring beside Send shows how close you are to your agent's nearest limit, or how full the context window is. Click it for each limit's reset time and what the chat cost, and **Compact** the chat when your agent offers it. A quiet line marks where the agent compacted, with its summary one click away.
- **[Catch up on a chat](https://docs.lumide.dev/ai#catching-up-on-a-chat)**: A chat with messages you haven't seen opens on a "New since 3:42 PM" line above the first one. **Jump to Newest** (`Option + End`) takes you to the end.
- **[Message times](https://docs.lumide.dev/ai#when-messages-came)**: A quiet time shows above a message you send after a half-hour pause or on another day. Hover any message for its time, or hold `Option` (`Alt`) over the chat to see them all.
- **[Fork from Here](https://docs.lumide.dev/ai#tool-approvals--diff-review)**: Right-click a message you sent and start a new chat from just before it, with the message ready to edit. The chat you forked and your files stay as they are. Claude and Codex offer it.
- **[Worktrees tidy up after themselves](https://docs.lumide.dev/ai#chats-in-a-worktree)**: Once a chat's work is in your branch, merged, squashed or rebased, Lumide removes its worktree and branch after a quiet day, including the ones earlier versions left behind. Anything with work of its own stays.
- **[Delete agent chats](https://docs.lumide.dev/ai#session-management)**: Delete a Claude or Codex chat from the history or the Agents sidebar, and it goes from the agent too.
- **[Agent notices](https://docs.lumide.dev/ai#session-management)**: What the agent wants you to know, such as a model it fell back to, shows above the message box. Agents that know you're signed out show **Sign in** as they start, before your first message fails.
- **Checked agent downloads**: Agents from the registry run at the exact version it lists, and a download that doesn't match the registry's checksum isn't installed.

#### ⚡ Speed and Memory
- **Lighter at idle**: An empty window takes about 121 MiB instead of 150 (MacBook Pro M1 Pro), and less once Lumide has been in the background for 30 seconds.
- **[The Dart analyzer stops when you're done](https://docs.lumide.dev/workspace/multi-root#language-servers-and-terminals)**: Once no Dart file has been open for 10 minutes, it stops and gives back 500 MiB or more (`language_servers.idle_timeout_minutes`). Your next Dart file, or a symbol search, starts it again.
- **Ready to type sooner**: A file opened from the command line is ready in 0.49 s instead of 0.56 s.

#### 🧩 Plugins
- **[No Dart SDK needed](https://docs.lumide.dev/plugins#no-dart-sdk-needed)**: Install plugins from pub.dev with no Dart or Flutter on your machine. Lumide carries a small Dart runtime for them, and moves the plugins you installed before over on its own. Your own Dart SDK and pub cache stay as they are.

#### 🐶 C.O.R.G.I.
- **[Open File from C.O.R.G.I.](https://docs.lumide.dev/git/corgi#staging-files--hunks)**: Press `F4` in a diff, a conflict or the changes list (`e` in a diff or the list), or double-click a file, to open it in the editor at that line.

#### 🗂️ Files
- **[Run in Terminal](https://docs.lumide.dev/terminal#opening-the-terminal)**: Right-click a shell script in Files and run it in a new terminal, from its own folder.

### Fixed
- **Agents on a remote workspace**: In a workspace opened over SSH, an agent such as OpenCode starts on the host, in the project's folder, instead of stopping at once with "(disconnected)". Signing in opens the agent's page on your machine, and a page that returns to `localhost`, as Codex's does, reaches the host.
- **Stopping programs on a remote workspace**: Stopping a run or an agent on an SSH host never touches a process on your machine, and a program whose host connection is gone for good shows as ended. A stubborn one could take down a local process with the same id.
- **Input methods on Windows**: The editor types what your input method commits once, without the letters you composed it from. Wubi turned `wq` into `wq你` or `你你` instead of `你`. Clicking away mid-composition no longer doubles what you type next.
- **Long agent chats open in seconds**: Reopening a chat where the agent ran thousands of commands no longer freezes Lumide. Each command made the rest of the chat slower to load, so a long one could take minutes.
- **No more slow starts on macOS**: About one launch in fifty took a second longer while the window resized. Lumide now places its window before drawing in it.
- **`lumide <folder> <file>` shows the file**: Opening a folder for the first time with files on the command line opens them in the editor, focused. The Welcome page used to stay up over them.
- **[GitHub sign-in for sharing](https://docs.lumide.dev/workspace/collaboration) stays signed in**: Lumide renews it before GitHub lets it expire, so the relay keeps taking your shared workspace after eight hours. If the relay still turns it down, the Sharing dialog says so and asks you to sign in again.
- **[Plugins that can't start stop trying](https://docs.lumide.dev/plugins#when-a-plugin-doesnt-start)**: A plugin that fails to start or crashes starts again by itself at most three times, then shows why on its card, with **Retry**. It used to start again each time you opened a file it waits for, with no reason given. A plugin you stop stays stopped.
- **Agents from the registry update**: An installed agent, such as Claude Agent, now downloads its newer release when the registry has one. It used to stay on the version first installed.
- **Chats whose conversation is gone say so**: Opening an earlier chat its agent no longer keeps, as Claude Code removes chats after 30 days, says so, with **New Chat Here** and **Remove from History**. It used to open an empty new chat in its place.
- **Keys in pop-out windows**: On macOS, the window in front takes the keys. Closing C.O.R.G.I. over Settings, `Cmd + W` closes Settings next, not a tab of the workspace behind it.
- **`Option + T` (`Alt + T`) changes the agent's effort**: In Agent Chat it moves the agent to its next reasoning effort, or turns thinking on or off. It used to do nothing.
- **Agent thoughts read right**: A thought holds what the agent sent, once. Each piece used to go in twice, so long thoughts read garbled.
- **[Follow the agent](https://docs.lumide.dev/ai#following-the-agent) skips the past**: Opening an earlier chat with Follow on no longer jumps the editor through every file that chat ever touched.
- **[Design Mode](https://docs.lumide.dev/ai#design-mode-for-flutter-apps) after a hot restart**: Design Mode and Inspect in a Raccoon app keep working after you hot restart it. They used to do nothing until the app ran again. An app that isn't in debug mode now says so.
- **`Cmd + 1` to `5` on the Welcome screen**: Your recent projects open even when a key remapper or an automation tool sends the key, and while you filter them the keys open the matches shown, in order. File › Open Recent lists them too.
- **A quiet menu bar**: A window hidden in the menu bar no longer keeps a CPU core busy until you show it.
- **Settings search finds pages by name**: Typing "MCP" or "Phones" lists the page and shows it in the results. Pages without setting rows used to say "No settings found".

---
Visit [lumide.dev](https://lumide.dev) for more.
