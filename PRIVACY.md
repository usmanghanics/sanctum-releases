# Privacy Policy

Last updated: 7 December 2026

Sanctum is software that runs on your computer and checks what AI agents do there before it happens. This policy explains what information Sanctum handles, where it is kept, and when anything leaves your computer.

## In short

- Sanctum has no account, no analytics, no advertising and no telemetry. Its developers receive nothing about you or how you use it.
- What Sanctum sees and decides stays on your computer. Something is sent elsewhere only in the cases listed below, most of which you or your organisation must turn on.

## What stays on your computer

- **The activity log**: the actions AI agents asked to take (such as commands, file paths and web addresses), what Sanctum decided and why. It is kept in Sanctum's folder in your home folder, which only your account can read.
- **Your settings**: your own rules, the approvals you asked Sanctum to remember, and your choices in Settings.
- **The classifier**: Sanctum's model reads what agents' tools return, on your computer. Nothing it reads is sent anywhere.

The log and settings stay until you remove them. Uninstalling Sanctum from its Settings moves its folder to the Trash.

## When Sanctum connects to the internet

1. **Installing.** The installer downloads Sanctum's model files from GitHub. As with any download, GitHub receives your IP address. GitHub's own privacy statement applies.
2. **Updates.** The app downloads a small file from GitHub that names the newest version. It sends no information about you or your computer. New versions also download from GitHub, and only when you choose to install them.
3. **A second opinion (optional, off unless you set it up).** You may choose a model to give a second opinion on actions Sanctum flags as high impact. For each such action, Sanctum then sends that model:
   - the agent's and the project's names;
   - your recent requests to the agent;
   - the action;
   - what Sanctum understood it to do and why it was flagged;
   - a short summary of the session.

   Secrets it recognises, such as keys and passwords, are removed first, and long text is shortened. Where this goes depends on your choice. With Anthropic's Claude, it goes to Anthropic under your own account and Anthropic's terms. With your company's gateway, it goes to that gateway. With a model running on your own computer, nothing leaves it. Your API key is kept in your system's secure storage (the Keychain on macOS).
4. **Your organisation (only if it enrols your computer).** If your organisation connects your computer to its Sanctum Console, Sanctum sends that console:
   - your computer's name and operating system, and Sanctum's version;
   - whether each agent is protected or paused;
   - whether the activity log is intact;
   - daily counts;
   - a summary of each decision: the agent, a description of the action, the decision, its reason and the rules involved.

   Your organisation runs that console, not Sanctum's developers. Its own policies govern what it does with this information.

## What Sanctum does not do

- It does not sell or share information, show advertising or track you across apps or websites.
- It does not send crash reports or usage statistics.
- It does not read your files for any purpose other than checking an agent's action.

## Your choices

- Turn the second opinion off in Settings at any time.
- Leave an organisation with `sanctum org leave`. Its console is told that your computer left.
- Remove everything by uninstalling Sanctum from its Settings.

## Children

Sanctum is a tool for people who use AI agents on their computers. It is not directed at children.

## Changes

If this policy changes, this page will change with it and show a new date. Changes that affect what leaves your computer will also be mentioned in the release notes.

## Contact

Questions about this policy, or about information Sanctum handles: the developers, Usman Ghani and Rayan Badar, at [usmanghanics.dev@gmail.com](mailto:usmanghanics.dev@gmail.com).
