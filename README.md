# Hobin Verse — Forge 1.20.1 Test Server

A temporary Minecraft Forge 1.20.1 server launched from GitHub Actions, exposed through Playit.gg.

## Run it
1. In **Settings → Secrets and variables → Actions**, add a repository secret named `PLAYIT_SECRET` (the Playit agent secret key). On the first run without it, the workflow starts an unclaimed agent and prints a Playit claim URL in the Actions logs.
2. Open **Actions → Forge 1.20.1 Test Server → Run workflow**.
3. Set `accept_eula` to true only after reading and accepting the [Minecraft EULA](https://www.minecraft.net/eula).
4. If this is your first Playit run, open the claim URL in the `Start Playit agent` step, claim the agent, then create a **Minecraft Java** tunnel targeting `127.0.0.1:25565`. Add the resulting agent secret as `PLAYIT_SECRET` and run the workflow again.
5. The public address is shown in the Playit dashboard. The workflow runs the test server for two minutes after it becomes ready, then stops it and saves the world cache.

## Add mods
Put Forge 1.20.1 server-compatible `.jar` files in `mods/` and commit them. The workflow copies them into the server's mods directory on each run. Clients need compatible mods too.

## Persistence
The workflow restores and saves world folders, player data (inside the world folder), server properties, ops and whitelist data using GitHub Actions cache. Cache is best-effort storage, not a guaranteed backup. Download the workflow artifact after a run for a portable backup when available.

## Security
This server uses `online-mode=false`. Unauthenticated users can impersonate usernames, including operator names. Keep the Playit address private, do not grant operator privileges to untrusted users, and do not use this as a public production server. Never commit Playit keys or other secrets.
