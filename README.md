# Zyxell's-Username-generator

> Expect updates every 24-288hours (1-12days) - nightly versions wont be updated and wont be maintained after they release so they wont have a Auto-update feature!
>
> if you find a bug please let me know so i can fix it!
> 
> ***any slurs that it generates are not my fault i was to lazy to write a safeguard for it so my bad :P, !has been added in Version 1.1.0 Geode!***
>
> The project Source code is publicly available (in Releases) :D
> 
> Note: if you want to learn the functions aka what does what I've added notes so you can learn and make your own software one day :)

A fast terminal tool that finds free usernames on Discord, Roblox, TikTok, Instagram, YouTube, GitHub, Twitch, Reddit and Minecraft.

## Menu
| Key | What everything does |
|---|---|
| 1 Generate Names | Make lists: random, pronounceable, digits, dictionary words, repeats/palindromes, or your own mask (`?l ?d ?a ?c ?v ?s`). Saves to a text file. |
| 2 Check Names | Type one or more names and see a per-platform table (available / taken / invalid) plus a rarity rating. |
| 3 Gen + Check | Generate and checks it in one go, with a live progress bar. |
| 4 Wordlist Check | Check every name in a .txt file (drag the file into the window). |
| 5 Username Hunter | Type a username. It builds up to thousands of variations (leet, separators, doubled/dropped letters, swapped keys, prefixes, suffixes, years...), checks them, then shows a numbered list of the free ones, closest first. Pick with `1,3,5-8`, `a` for all - picks are copied to the clipboard. `c 3` applies #3 to your account. |
| 6 Rare Finder | Builds the rarest names (2-3 characters, real words, 4-letter gems, patterns/palindromes), rarest first, and checks them. With **auto-apply** on, the first hit at your chosen tier is applied to your account automatically, then it stops. |
| 7 View Hits | Everything found so far (`x` copies all names, `c` clears). |
| 8 Settings | Threads, delay, timeout, retries, proxies, rarity tier, credentials, **Test platforms**, open data folder. |
| 9 Reset Config | Back to defaults. |

Press a platform's letter (D R T I Y G W E M) to switch it on/off - several at once is fine, a name only counts as a hit if it's free on **all** selected platforms. `A` = all, `N` = none. **Ctrl+C** stops a run and returns to the menu.

Rarity tiers: COMMON < UNCOMMON < RARE < EPIC < LEGENDARY (shorter, cleaner, real words and patterns score higher).

## Auto-apply
Supported on **Discord**, **Roblox** and **Minecraft** (the others have no public way to change a name). Add your own account details under *Settings > Credentials*. They are stored in plain text in your data folder and only sent to that platform.
- Discord: your token + password. Automating a user account breaks Discord's Terms of Service and can get it banned.
- Roblox: `.ROBLOSECURITY` cookie + password. Roblox charges Robux for username changes.
- Minecraft: access token.

Each run asks you to confirm, applies at most one name, and gives up after 3 failed attempts. **The auto-apply calls have not been tested against the live services** - try it on a throwaway account first.

## Proxies (optional)
Settings > Use proxies, then put one proxy per line in `proxies.txt` in the data folder: `host:port`, `user:pass@host:port`, `host:port:user:pass`, or `socks5://host:port`. Proxies rotate, rate-limited ones cool down, dead ones are dropped. With proxies on, the tool never falls back to your own IP.

## Good to know
- Use **Settings > Test platforms** first - it tells you which checkers work from your network.
- TikTok and Instagram are best-effort: "available" means no public profile, and banned/reserved names can still be refused.
- Too many errors? Lower threads, raise the delay, or use proxies.
- Data lives in `%APPDATA%\ZyxSniper` (config, hits, generated lists, picked names).

## Building
Go 1.21+, no external packages.
- Linux/macOS: `./build.sh` (needs `makensis` for the installer) - cross-compiles the Windows exe + `dist/ZyxSniper-Setup-1.0.0.exe`.
- Windows: `build.bat` (install NSIS for the installer).
- Run tests: `go test ./...`

Porting to another language? The logic is small: per-platform check functions (`platforms.go`), a worker pool with retry/rate-limit/proxy rotation (`engine.go`), name generators (`generator.go`, `rare.go`, `hunter.go`), and a menu (`main.go`, `actions.go`)
