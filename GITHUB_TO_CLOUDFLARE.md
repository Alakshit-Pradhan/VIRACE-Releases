# From GitHub to Cloudflare: the complete guide for map packs

This guide explains how the VIRACE maps (Mumbai, Switzerland and all others) are hosted on GitHub first, and how to move them to Cloudflare later. Every step is written down. Read it once from start to end, then begin.

## 1. The basics

- **Pack** = one finished map file. It holds game data only, no program code.
- **packs.json** = the list of packs. The game reads it first: which packs exist, how big they are, and whether a download arrived undamaged.
- **GitHub Releases** = where the packs are for now. Free.
- **Cloudflare R2** = Cloudflare's file storage. Downloads cost nothing. Made for very many players.

Players do not have to do anything special. They pick a map in the game; the game downloads it, checks it and installs it.

| | GitHub Releases | Cloudflare R2 |
|---|---|---|
| Cost | Free | Free up to 10 GB, then about 0.015 dollars per GB each month |
| Card needed? | No | Yes |
| Own domain needed? | No | Yes |
| Size of one file | Under 2 GB | Larger files work too |
| Cost of downloads | None | None |
| Very heavy traffic | GitHub may slow the downloads or limit the account | No problem |

## 2. When to move

Stay on GitHub as long as it works well. Move to Cloudflare when one of these happens:

- Thousands of people download maps every month.
- Players say that downloads are very slow or stop.
- GitHub writes to you about heavy use.

Moving early brings nothing, because Cloudflare needs a card and a domain.

## 3. How to put a pack on GitHub

1. After the game build is finished, make the folder with the packs. This command uploads nothing:

```
python Tools/package_web_packs.py
```

2. At the end it prints three `gh` commands. Run them in this order:
   - the first makes a new release
   - the second uploads the map files
   - the third uploads `packs.json`
3. **Always upload packs.json last.** Otherwise the game gets a list of files that are not there yet.
4. Open VIRACE-Releases in the browser, go to Releases, and check that all files are there.
5. Open the game on a phone, download one small pack, and drive on that map.

**Important:** a pack only works with the game build it was made with. For every new build whose packs go online, raise `ContentVersion` by one in `Config/DefaultGame.ini` and set a new `Tag`, for example `packs-v2`.

## 4. Prepare Cloudflare (only once)

You have to do this part yourself, because it needs your password and card. Never send a password or card number to anyone in a chat.

1. Make an account at dash.cloudflare.com and verify your email address.
2. Turn on two-factor sign-in (2FA).
3. Get a domain, for example `yourname.com`. You can buy it from Cloudflare. If you have one from another company, add it to your Cloudflare account.
4. Open **R2** in the menu on the left and activate it. A card is asked for here.
5. Set a **budget alert** in Billing, for example 5 dollars. You get an email if costs rise.
6. In R2, choose **Create bucket**. Name: `virace-packs`.
7. In the bucket's **Settings**, open **Custom Domains** and connect `packs.yourname.com`. Wait until its status is Active.

**Do not use the r2.dev address.** Cloudflare says it is not for real use, and it slows down when there are many downloads.

## 5. Upload the files to Cloudflare

The free program **rclone** is good for large files. If the connection breaks, you can simply run it again.

1. Get rclone from rclone.org.
2. In Cloudflare, open R2, then **Manage API Tokens**. Make a token with Object Read and Write only, for the bucket `virace-packs` only.
3. The two keys of the token are shown only once. Keep them in a password manager. Show them to nobody and never put them on GitHub.
4. Run `rclone config` and make a new remote:
   - name: `r2`
   - type: `s3`
   - provider: `Cloudflare`
   - the two keys and the endpoint: as shown by Cloudflare
5. Send the files. The folder name must be the same as the game's `Tag`:

```
rclone copy "PACKS_FOLDER" r2:virace-packs/packs-v1 --exclude packs.json --progress
rclone copy "PACKS_FOLDER/packs.json" r2:virace-packs/packs-v1 --progress
```

6. Check that everything arrived:

```
rclone check "PACKS_FOLDER" r2:virace-packs/packs-v1
```

7. Open this address in the browser. You should see the list:

```
https://packs.yourname.com/packs-v1/packs.json
```

## 6. Tell the game the new address

In `Config/DefaultGame.ini`, below `[Virace.WebPacks]`, change these two lines:

```
BaseUrl=https://packs.yourname.com
OwnHost=packs.yourname.com
```

- `BaseUrl` = where the files are. No `/` at the end.
- `OwnHost` = protection. The game downloads only from GitHub and from this one address, from nowhere else.
- If the packs belong to a new build, raise `Tag` and `ContentVersion` too.

Then make a new build and publish the update.

## 7. What happens to players with the old version

Their game still downloads from GitHub. So:

- **Do not delete the old GitHub release at once.**
- Keep it for at least 2 to 3 months, until most players have updated.
- Maps that are already on a phone keep working.

## 8. Checklist before you switch

- [ ] `packs.json` opens in the browser
- [ ] `rclone check` reports no differences
- [ ] A small pack was downloaded on a phone, and the map works
- [ ] A download was paused and continued from the same point
- [ ] It also works on mobile data
- [ ] The budget alert is set
- [ ] The old GitHub release is still online

## 9. If something goes wrong

| Problem | What to do |
|---|---|
| The game shows no list of maps | Compare `BaseUrl`, `OwnHost` and `Tag` letter by letter |
| The browser shows 404 | The folder name differs from `Tag`, or the file is not there |
| Error 429 | You are using the r2.dev address. Use your own domain |
| Error after a download | The file is incomplete. Run `rclone copy` again |
| A pack does not work in an old game | It belongs to another build. Check `Tag` and `ContentVersion` |
| Nothing works any more | Put the GitHub address back into `BaseUrl` and publish a new build |

The GitHub address, to go back:

```
https://github.com/Alakshit-Pradhan/VIRACE-Releases/releases/download
```

## 10. Never forget

- Never put source code, original project files or keys in a public place. Finished packs only.
- Files first, `packs.json` last.
- Close the old place only when the new one works on a phone.
- Before the game goes on Google Play, read Google's rules: downloading program code from outside is forbidden. Whether data packs of this size may come from outside must be confirmed then. If not, Google's own pack system is used.

Prices and rules can change. Before you start, look at Cloudflare's R2 pricing page and GitHub's page about releases.
