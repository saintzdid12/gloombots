<div align="center">

<h1>GloomBots</h1>

<p><b>A team of AI bots that live on your PC, in your cloud and in Discord.</b><br>
Each bot has one job, its own memory and its own computer, and runs on the Claude or ChatGPT plan you already pay for.</p>

<p>
<a href="https://github.com/saintzdid12/gloombots/releases/latest"><b>Download for Windows</b></a> &nbsp;·&nbsp;
<a href="#get-started">Get started</a> &nbsp;·&nbsp;
<a href="#host-it-yourself">Self-host</a>
</p>

<sub><a href="https://github.com/saintzdid12/gloombots/releases/latest">latest release</a> · free for personal use · based on dusk bot</sub>

</div>

<br>

<p align="center"><img src="assets/shots/home.webp" alt="The GloomBots home screen: the bot team stands along the bottom over the animated particle city background" width="100%"></p>

<p align="center"><img src="assets/shots/home-crew.gif" alt="Hovering across the home screen: each bot leans in, and a speech bubble shows its mood" width="78%"><br><sub>Working bots bob, sleeping ones doze, and the one that needs you says so.</sub></p>

## A bot that builds bots

Tell **Patch** the job in one sentence. It asks at most a couple of questions, checks whether a ready-made bot already fits, then builds one that does exactly that job. Every bot it makes has a written list of what it must never do. It also gets only the skills its job uses, and any tools it doesn't need are switched off: a chat-only bot gets no computer, and a writer gets no terminal.

<p align="center"><img src="assets/shots/patch.webp" alt="New bot, with Patch pinned at the top: Not sure what you need? Let Patch build it" width="100%"></p>

## A bot that reviews the others

Make **Warden** your approval reviewer. When another bot asks to do something, Warden looks first and lets the plainly safe work through, like running tests or editing files in its own folder. Anything that sends, pays, deletes, touches a password or changes a setting still comes to you. Warden can't say no for you, and its rules are just its instructions, so you edit them in plain words.

## Bots that get better on their own

Give any bot a **weekly checkup**. It reads its own chats from the past week, finds what went wrong more than once, and fixes it: a fact goes to its memory, a procedure it keeps fumbling becomes a skill. A change to its instructions waits for your yes.

## Bots that wake up when something happens

Routines aren't only on a timer. A bot can start work:

- **on a schedule**: every weekday at 8, or once a week on Friday;
- **when something happens in an app**: a new email from a client, a new GitHub issue, a form answer;
- **when another app calls it**: a private link for CI, your store, Zapier or your own scripts;
- **when your AI limit resets**, to finish what it was doing.

Set them up from the bot's panel, or just ask the bot in chat.

<p align="center"><img src="assets/shots/routines.webp" alt="Rivet's routines: a nightly check, a CI webhook, and the Add a routine menu" width="56%"></p>

## Share a bot as a link

**Copy template link** turns any bot into a link. Anyone with GloomBots pastes it into New bot and gets a bot set up the same way: look, instructions, skills, schedules (paused) and tool limits. Its memory, chats, files, logins and connected accounts never leave your PC, and anything that looks like a key or password is blanked out of the link.

<p align="center"><img src="assets/shots/shared.webp" alt="New bot filled in from a pasted template link, marked Shared with you" width="100%"></p>

## And under the hood

| | |
| --- | --- |
| **Switch models mid-conversation** | Move a bot from Claude to ChatGPT halfway through a task and it carries the conversation over. |
| **A computer that doesn't burn tokens** | On a cloud workspace, bots read pages by their structure and only take a screenshot when they need to look. |
| **Discord built in** | Link once. DM your bot or mention it in a server and it answers with your own model. |
| **A cloud for your friends** | Send an invite link and each friend gets a private workspace on your server. |
| **A vault bots can't read** | Save a login once. Bots type it in or hand it to a tool without ever seeing it. |
| **Rooms** | Put bots in one thread and they report in and hand work to each other. |

<table>
<tr>
<td width="50%"><img src="assets/shots/chat-nova.webp" alt="Nova answers a price question with a table, the script it ran and a CSV file"></td>
<td width="50%"><img src="assets/shots/room.webp" alt="The Shop standup room: Nova, Quill, Rivet and Echo each report in"></td>
</tr>
<tr>
<td><sub><b>Real answers.</b> Nova compares prices, shows its work and hands over the CSV.</sub></td>
<td><sub><b>Rooms.</b> Four bots give a standup in one thread.</sub></td>
</tr>
</table>

## Make it yours

Thirteen themes and fifteen moving backgrounds: a rotating ASCII planet, a spinning donut, demo-scene fire, a moonlit sea, metaballs, digital rain, a neon horizon, a hyperdrive jump, a particle city and more. Draw the ASCII ones as a dot matrix, halftone, glowing phosphor, full color or drifting particles, pick any accent and app color, or use your own image. Animation pauses when the window is hidden and follows your reduced-motion setting.

<p align="center"><img src="assets/shots/backgrounds.webp" alt="Eight of the moving backgrounds: an ASCII planet as a dot matrix, a halftone spinning donut, ASCII fire, a moonlit sea, metaballs as particles, halftone digital rain, a neon horizon and a hyperdrive jump" width="100%"></p>

## Get started

1. [Download the latest installer](https://github.com/saintzdid12/gloombots/releases/latest) (`GloomBots-x.y.z-setup.exe`) and run it.
2. Sign in to your own Claude or ChatGPT account inside the app. Usage counts against your own plan.
3. Press **Have Patch build one**, or pick a ready-made bot.

**Joining a friend's cloud.** Open **Connect a server → Invite to cloud** and paste the invite link you were sent. You get a private workspace; nobody else sees your bots or accounts.

**Updates.** The app checks this page and shows an update button. Nothing installs without your click.

The installer is not code-signed yet, so Windows SmartScreen may warn you: choose **More info → Run anyway**. Every release lists SHA-256 checksums.

## Host it yourself

Each release includes `gloombots-server-x.y.z.tgz`: the compiled server and app with Docker Compose instructions for running your own workspace on a Linux server.

## Credits and license

GloomBots is a noncommercial fork of [dusk bot](https://github.com/DuskBotAI/duskbot), and distributed builds include its license notices. See [LICENSE](LICENSE) for the PolyForm Noncommercial terms.
