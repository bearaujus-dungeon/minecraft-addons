# Get help with a Minecraft mod

[Report a bug](https://github.com/bearaujus-dungeon/minecraft-addons/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/bearaujus-dungeon/minecraft-addons/issues/new?template=feature_request.yml) · [Ask a question](https://github.com/bearaujus-dungeon/minecraft-addons/issues/new?template=question.yml) · [Report a conflict](https://github.com/bearaujus-dungeon/minecraft-addons/issues/new?template=compatibility_report.yml)

## Find your versions

| What we need | Where to look | Example |
| --- | --- | --- |
| Minecraft Java Edition | The title screen or the game version in your launcher | `26.4.1` |
| Bearaujus mod | The name of the file in your mods folder, or its entry in Mod Menu | `1.0.0+26.4` |
| Fabric Loader | The Fabric installation in your launcher or the first lines of the game log | `0.20.1` |
| Fabric API | The Fabric API file in your mods folder | `0.170.0+26.4.1` |

If you joined a server, share what you can see on your computer. Write **unknown** for details only the host can check. If you cannot launch the game, say where it stopped.

### Why does my file say 26.4 when I play 26.4.1?

The same mod file covers the **26.4.x** family. Fabric API must match your exact game version. Please report the full Minecraft version anyway. It helps us reproduce a problem that may affect just one patch.

[Check the tested versions and requirements](https://minecraft.bearaujus.com/mods) · [Identify an older mod name](PROJECTS.md)

## Describe the problem

Use a short title that names the mod and the symptom. For example, **Sleep Progress still shows two sleepers after a player gets up**.

1. Tell us whether you play solo, host a world or join another server.
2. Give the shortest steps that show the problem. Explain what you expected and what actually happened.
3. If another mod seems involved, include its name and version. If possible, compare with and without it in a separate test world. Don’t risk your main save.

A crash report is optional. You don’t need a log or a test world to [ask a question](https://github.com/bearaujus-dungeon/minecraft-addons/issues/new?template=question.yml) or [suggest a feature](https://github.com/bearaujus-dungeon/minecraft-addons/issues/new?template=feature_request.yml).

## Share a safe log excerpt

Look in the affected game profile or server folder for `logs/latest.log` or a file under `crash-reports/`. Copy only the relevant lines around the error. Check screenshots too.

Remove names, account details, private chat, server addresses, coordinates, tokens, session IDs and local file paths that show your real name. Never attach a world, full configuration folder, private build or mod file. [Use private contact for security reports](SECURITY.md).

## Follow up

[Search open and closed issues](https://github.com/bearaujus-dungeon/minecraft-addons/issues?q=is%3Aissue). Add new evidence to the matching report. If someone asks for more information, reply in the same thread so the steps and results stay together.

For permissions or a private request, email [modrinth@bearaujus.com](mailto:modrinth@bearaujus.com). [See what to include](CONTACT.md).
