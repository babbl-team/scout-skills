# Scout Skills

Free skills that teach Claude and other AI agents how to do creator marketing jobs on YouTube, from Babbl Labs.

## The skills

1. [Estimate a YouTube sponsorship rate](youtube-sponsorship-rate-estimate): Get a rough price range for a sponsored video, integrated read, pre-roll or Short from a channel's views and the format.
2. [Find YouTube channels like one you already sponsor](find-similar-youtube-channels): Build a sponsorship shortlist of creators similar to a channel that already works for you.
3. [See who sponsors a YouTube channel](who-sponsors-this-channel): Find which brands have sponsored a creator, how often and how recently, before you reach out.
4. [Track a competitor's YouTube sponsorships](competitor-sponsorship-tracker): See which creators a brand has sponsored, which deals it renewed, and turn that into your own shortlist.
5. [Vet a YouTube creator before you sponsor](creator-vetting-check): Check a creator for fit and red flags: views trend, comments, past sponsors and audience.
6. [Turn a brand brief into a creator shortlist](brief-to-creator-shortlist): Read a brand's website, write a one-page creator brief, then build a YouTube shortlist from it.
7. [Write a YouTube creator outreach email](creator-outreach-email): A short first email and one follow-up that ask a creator for a sponsorship rate.
8. [Get introduced to a YouTube creator](creator-intro-request): Pick the creators you want to meet and ask for an intro instead of sending a cold email.
9. [Check a sponsored video went live right](sponsored-video-check): Check the read, link, code, disclosure and early views on a live sponsored YouTube video.

Each folder holds one `SKILL.md`, a plain text file you can read before you use it and edit to fit how your team works.

## Install in Claude

Claude app (web or desktop):

1. Download this repo (Code, then Download ZIP) and unzip it.
2. Zip the one skill folder you want, such as `creator-vetting-check`.
3. In Settings, then Capabilities, turn on code execution and file creation.
4. Open Plugins in the sidebar, choose Add, then Upload plugin, and pick your zip. If you see Customize instead of Plugins, go to Customize, then Skills, and upload it there.

Claude Code: copy the skill folder into `~/.claude/skills/`, or into `.claude/skills/` inside a project to share it with your team.

Then ask for the job in plain words, such as "vet this YouTube creator before we sponsor them".

## Good to know

The skills are built on Scout, Babbl Labs' YouTube sponsorship research tool, and work best with it connected. Without it, each one runs from public info, which is slower and less complete.

You can also use them without installing anything: [babbl-labs.com/skills](https://www.babbl-labs.com/skills).

## License

[MIT](LICENSE)
