<div align="center">

<h1>GloomBots</h1>

<p><b>A team of AI bots that live on your PC, in your cloud and in Discord.</b><br>
Each bot has its own job, memory and computer, and runs on the Claude or ChatGPT plan you already pay for.</p>

<p>
<a href="https://github.com/saintzdid12/gloombots/releases/latest"><b>Download for Windows</b></a> &nbsp;·&nbsp;
<a href="#get-started">Get started</a> &nbsp;·&nbsp;
<a href="#host-it-yourself">Self-host</a>
</p>

<sub><a href="https://github.com/saintzdid12/gloombots/releases/latest">latest release</a> · free for personal use · based on dusk bot</sub>

</div>

<br>

<p align="center"><img src="assets/shots/home-noir.webp" alt="The GloomBots home screen: the bot team stands along the bottom over the animated particle city background" width="100%"></p>

## What it is

GloomBots is a Windows app where your AI helpers are contacts. Make a bot, give it one job in plain words, and message it like a coworker. It works on a computer of its own, keeps notes on how you like things done, and stops to ask when something needs you.

Your bots run on your own model sign-in. Chats, files and memory stay on your PC, or on a server you choose. Link Discord and the same bot answers your DMs and mentions there.

<p align="center"><img src="assets/shots/home-crew.gif" alt="Hovering across the home screen: each bot leans in, and a speech bubble shows its mood" width="78%"><br><sub>The home screen. Bots that are working bob, sleeping ones doze, and the one that needs you says so.</sub></p>

## What bots can do

| | |
| --- | --- |
| **Work on their own computer** | On a cloud workspace, bots get a desktop with a real browser. They read pages by their structure and only take a screenshot when they need to see something, so tasks stay quick and cheap. |
| **Keep one conversation going** | Each conversation is one continuous thread. Switch a bot from Claude to ChatGPT mid-task and it carries the conversation over. |
| **Answer on Discord** | Link your Discord once. DM your bot or mention it in a server and it replies with your own model and account. |
| **Run on a schedule** | Ask once and it becomes a routine: every weekday at 8, every two hours, or when a webhook arrives. |
| **Ask before the risky stuff** | Questions come to you as a card you answer in one tap. You choose how much each bot may do alone. |
| **Remember you** | Every bot keeps notes you can read and edit. |
| **Work together** | Put bots in a room and they report in and hand work to each other. |

## Chat and rooms

<table>
<tr>
<td width="50%"><img src="assets/shots/chat-nova.webp" alt="Nova answers a price question with a table, the script it ran and a CSV file"></td>
<td width="50%"><img src="assets/shots/chat-quill.webp" alt="Quill drafts a holiday email and asks which subject line to use, with three choices"></td>
</tr>
<tr>
<td><sub><b>Real answers.</b> Nova compares prices, shows its work and hands over the CSV.</sub></td>
<td><sub><b>Questions as cards.</b> Quill asks which subject line to send.</sub></td>
</tr>
<tr>
<td><img src="assets/shots/room.webp" alt="The Shop standup room: Nova, Quill, Rivet and Echo each report in"></td>
<td><img src="assets/shots/panel.webp" alt="Nova's panel: routines, conversations, model, computer, files, memory and skills"></td>
</tr>
<tr>
<td><sub><b>Rooms.</b> Four bots give a standup in one thread.</sub></td>
<td><sub><b>The bot panel.</b> Routines, model, computer, files, memory and skills.</sub></td>
</tr>
</table>

## Make a bot

Pick a body, eyes and color, then start from one of 118 ready-made jobs or write your own instructions. Ready-made bots come with the skills and starting notes for their job. Their routines are included too, switched off until you turn them on.

<p align="center"><img src="assets/shots/newbot.webp" alt="Create new bot: mascot styles, eyes, colors and a grid of templates" width="100%"></p>

## Make it yours

Seven themes and a set of animated backgrounds: particle city, northern lights, digital rain, ASCII tides, a withering garden, Christmas night and more. You can also use your own image. Motion stops when the window is hidden and respects reduced-motion settings.

<p align="center"><img src="assets/themes.png" alt="Four backgrounds: particle city, northern lights, digital rain and Christmas night" width="100%"></p>

## Get started

1. [Download the latest installer](https://github.com/saintzdid12/gloombots/releases/latest) (`GloomBots-x.y.z-setup.exe`) and run it.
2. Sign in to your own Claude or ChatGPT account inside the app. Usage counts against your own plan.
3. Pick a bot from the home screen and give it a job.

**Joining a friend's cloud.** Open **Connect a server → Invite to cloud** and paste the invite link you were sent. You get a private workspace; nobody else sees your bots or accounts.

**Updates.** The app checks this page and shows an update button. Nothing installs without your click.

The installer is not code-signed yet, so Windows SmartScreen may warn you: choose **More info → Run anyway**. Every release lists SHA-256 checksums.

## Host it yourself

Each release includes `gloombots-server-x.y.z.tgz`: the compiled server and app with Docker Compose instructions for running your own workspace on a Linux server.

## Credits and license

GloomBots is a noncommercial fork of [dusk bot](https://github.com/DuskBotAI/duskbot), and distributed builds include its license notices. See [LICENSE](LICENSE) for the PolyForm Noncommercial terms.
