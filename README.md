# ugc-reel

A Claude Code skill that turns a reference reel (or a list of beats you typed) into a short, caption-driven UGC-style product ad, generated on Enhancor's Seedance 2.5 with your own API key and cut on your own machine with ffmpeg.

You answer a short intake, edit a preview, say `generate` once, and get back a finished vertical reel plus a clean no-caption master in a dated folder. The whole script lives in burned-in captions. There is no voiceover and no lip-sync, which is a big part of what keeps AI footage believable.

It also works as a plain video editor for footage you already have: trim a clip, add captions, resize it for Reels, TikTok, Stories or the feed, and get a few caption variants to test. That part is free, needs no Enhancor account, and is covered first in **Quick start: editing videos you already have** below.

If you are skimming and only want to edit videos, read the Quick start and "For teammates". If you also want to generate new AI footage, read "What it costs" and the Enhancor step in Setup. The rest can wait until your first run.

## Quick start: editing videos you already have

This is the part most of the team will use day to day. You give Claude a video (a phone clip, a creator video, an old ad, b-roll) and tell it what you want in plain English. Everything runs on your own computer with ffmpeg. Nothing is uploaded, posted or published, and no credits are spent.

**What it can do with an existing video**

| You want | What to say to Claude | What you get |
|---|---|---|
| Captions burned in | "Add captions to this video: *[your lines]*" or "write the captions for me" | A captioned MP4 plus a clean no-caption copy |
| Cut a dead start or end | "Trim the first 2 seconds" / "cut it at 0:12" | A trimmed copy (the original is never touched) |
| Vertical for Reels / TikTok / Stories | "Make it 9:16" | 1080x1920 (or 720x1280 for small sources), cropped or fitted over a blurred background |
| Square or 4:5 for the feed | "Make a square version" / "make a 4:5 for the IG feed" | 1080x1080 or 1080x1350 with captions re-placed for that size |
| Several versions to test | "Give me 4 caption variants testing different hooks" | One video per variant, same body captions, different opening line |
| Keep or remove the sound | "Keep the original audio" / "strip the audio" | Audio kept, or a silent cut (ads default to silent) |
| Cover old text or a watermark | "There's old text at the top, cover it" | Captions drawn on a solid box over it |

**A typical session**

1. Open Claude Code (desktop app or terminal) in any folder and type `/ugc-reel`.
2. Say something like: *"I have an existing video I want to caption for an Instagram Reel. Here's the file: `C:\Users\you\Videos\pour-over.mp4`. Just one version, keep the audio."* Saying "existing video" up front sends the skill straight to its editing route (Route D) and skips everything about generation.
3. Claude looks at the clip (length, size, the shots in it, any speech or text already on it) and asks only what applies: keep the audio, cover old text, trim a slow start, whether a person on screen is cleared to appear in ads.
4. It shows you a caption sheet: each caption's text and the seconds it is on screen. Edit anything in plain words ("make the second line shorter", "move the last caption to 8 seconds"). Nothing renders until you type **render**.
5. You get the finished files in a dated folder (by default `<UGC Library>/campaigns/<date - brand - product>/`, or any folder you name): `YYYYMMDD - Hook v1.mp4` with captions and `YYYYMMDD - Hook v1 (no captions).mp4` without. Ask for another size and it makes that too.

**Good to know**

- **One version is fine.** The skill defaults to four caption variants because it was built for ad testing. For a normal post, say "just one version".
- **Organic posts vs. ads.** For a normal social post you can stop once you have the files. "Approved for testing" (the ad-name filing and the naming sheet, Stage 6) and the Meta upload sheet are only for paid ads. Don't say "approved for testing" unless the cut is going into Meta Ads.
- **Caption style.** Captions are white bold text with a dark outline (Montserrat if installed, otherwise Arial Bold), at the top of the frame, with the product name at the bottom when the pack is on screen. They are written in a casual creator voice and follow Grace's claims rules from the brand profile (no stats, no medical claims, no prices). If you give Claude your exact words, it uses them as written and tells you if a line breaks a claims rule.
- **Positions.** Ask for "captions at the bottom", "bigger captions" or "move the crop up so her face stays in" and it adjusts and shows you stills before re-rendering.
- **Several clips** can be done in one session; each gets its own set of files.
- **Your original is never overwritten.** New edits get a new version number (v2, v3...), and older versions move to `Previous versions/` in the campaign folder.
- **Links work too.** Paste a TikTok, Reel or YouTube Short link and it downloads the clip with yt-dlp (only use videos you have the rights to).

**Running the editing scripts yourself (optional)**

Claude runs these for you; they are here for anyone who wants to script a quick resize. Run them in **Git Bash** on Windows (or Terminal on a Mac).

```bash
B=~/.claude/skills/ugc-reel/bin

# Resize to 9:16 for Reels/TikTok, no captions, keep the audio
bash $B/reformat.sh "in.mp4" none "out 9x16.mp4" --size 1080x1920

# Square for the feed; fit the whole frame over a blurred copy instead of cropping
bash $B/reformat.sh "in.mp4" none "out square.mp4" --size 1080x1080 --mode pad

# 4:5 for the Instagram feed, trimmed to 1.5 s–14 s, crop window nudged toward the top, silent
bash $B/reformat.sh "in.mp4" none "out 4x5.mp4" --size 1080x1350 --y 0.3 --start 1.5 --end 14 --audio strip

# Preview the crop as four stills before encoding anything
bash $B/reformat.sh "in.mp4" none --preview ./crop-check --size 1080x1080

# Burn captions from a caption file (format below); caption size adapts to --size.
# The script's default margins are tight feed margins, so for 9:16 posts push captions clear of the app buttons:
bash $B/reformat.sh "in.mp4" caps.json "out captioned.mp4" --size 1080x1920 --top-margin 270 --bottom-margin 480
```

Options: `--size WxH`, `--mode crop|pad`, `--x` / `--y` (crop position, 0 to 1; 0.5 is centred), `--start` / `--end` (seconds), `--audio keep|strip`, `--cap-size`, `--top-margin`, `--bottom-margin`, `--crf 18|19|20`. The script refuses to overwrite an existing file. A caption file is a small JSON list of lines with start and end times:

```json
{
  "font": "Montserrat", "size": 60, "play_res": [720, 1280],
  "captions": [
    {"start": 0.3, "end": 2.6, "pos": "top", "text": "my morning cup\nactually does something"},
    {"start": 4.8, "end": 7.6, "pos": "bottom", "text": "Grace Coffee"}
  ]
}
```

`\n` breaks a line, `"pos"` is `top` or `bottom`, and `"box": true` on a line puts it on a solid box (`"box_color"` / `"box_text_color"` at the top level set its colours, e.g. `"FFFFFF"` / `"000000"` for black text on white). More recipes (jump cuts, speed-ups, frame grabs) are in `references/assembly.md`.

**Common sizes**

| Where it's posted | Size | Say |
|---|---|---|
| Reels, TikTok, Stories, Shorts | 1080x1920 (9:16) | "9:16" / "vertical" |
| Instagram / Facebook feed | 1080x1350 (4:5) | "4:5" |
| Square feed post | 1080x1080 (1:1) | "square" |
| Grace's Meta feed ads | 1100x1080 | "feed version for ads" (the ad default) |

Keep text out of the top and bottom ~15% of a 9:16 video if it will be posted to TikTok or Reels; the app's buttons and caption sit there. When Claude makes the 9:16 cut through the skill, its caption margins already allow for this; when you run `reformat.sh` yourself, pass the `--top-margin` / `--bottom-margin` shown above.

## What to expect

The first time you open it, the skill interviews you. It explains itself, checks the command-line tools it needs and offers to install the missing ones, walks you through connecting your Enhancor account, then asks about your brand in three short blocks: your products (what they look like, how big they are, where a packshot lives), what your creators may and may not claim, and how your captions should sound. The answers go into a brand profile in a library folder you pick (default `~/UGC Library`) and are never asked again.

Start with reference reels. Each one you feed it gets broken down locally (cut detection, contact sheets, a whisper transcript, and Claude looking at the frames itself), adapted to your product, generated once, QC'd on frames, and cut. When you approve the result it is saved as a template. The first three to five templates are where the look and the caption voice get settled. After that you can skip references and describe a new reel from hand-written beats; the skill writes the prompt in the style your approved templates established. Beats first, with an empty library, also works. It just takes more rounds.

What it costs: generation is the only step that spends money, about $0.27 per second at 720p, so a 13 s reel is roughly $3.50, billed to your Enhancor credits. The skill always shows the price and waits for the typed word `generate` before spending anything. A queued job cannot be cancelled. Editing, captions, caption variants, frame QC and re-cuts are free. A 13 s clip takes Enhancor about six minutes to render.

It never posts or publishes. The brand profile is its only source of brand truth, so it does not browse the web or your site, and asks you when something is missing. Nothing gets installed without a yes from you.

## Setup (about ten minutes, once per machine)

1. Install the skill. Put the `ugc-reel` folder in `~/.claude/skills/` (or in a project's `.claude/skills/`). Open Claude Code and type `/ugc-reel`. Onboarding starts on its own.

2. Tools. The skill runs `bin/doctor.sh` and offers to install what is missing. On a Mac with Homebrew that is:

   ```bash
   brew install ffmpeg-full yt-dlp whisper-cpp jq
   ```

   `ffmpeg-full` matters: the plain `ffmpeg` formula no longer includes libass, which burns the captions. `yt-dlp` fetches pasted TikTok, Reel and Short links. `whisper-cpp` transcribes the reference's speech locally; the doctor also downloads its model (`ggml-base.bin`, about 150 MB) on request. On Linux, install the same tools with your package manager; the doctor prints what it could not find.

   On Windows the helpers run under Git Bash (which Claude Code uses as its shell), and `doctor.sh --install` uses winget:

   ```bash
   winget install -e --id Gyan.FFmpeg --source winget        # includes libass
   winget install -e --id yt-dlp.yt-dlp --source winget
   winget install -e --id jqlang.jq --source winget
   winget install -e --id Python.Python.3.12 --source winget # the python3 in WindowsApps is only a Microsoft Store stub
   ```

   whisper.cpp has no winget package, so the doctor unzips the official Windows build into `~/.config/ugc-reel/whisper/`. If a tool still shows as missing after installing, restart Claude Code so it picks up the new `PATH`.

3. Connect Enhancor. You need an Enhancor account with credits. Copy your API key from https://app.enhancor.ai/api-dashboard, then run this in a real terminal window:

   ```bash
   bash ~/.claude/skills/ugc-reel/bin/enhancor.sh setup-key
   ```

   It asks for the key with hidden input, tests it with a free call that queues nothing, and stores it in your macOS Keychain (on Linux, in `~/.config/ugc-reel/enhancor.key` with permissions 600; on Windows, in the same file, locked to your user with `icacls`). On Windows, run it in a **Git Bash** window, not PowerShell, where `bash` may start WSL instead. The key is never typed into chat, never printed, never written into a project file. If you paste it into chat by mistake, rotate it in the Enhancor dashboard and run `setup-key` again.

4. File staging (optional). Enhancor fetches product images by URL. If your packshots already sit at public URLs (your website, a CDN), you are done. If they are local files, or you want beat repairs (which upload a still cut from a take), give the skill somewhere to put files. Edit `~/.config/ugc-reel/config.env`:

   - `UGC_UPLOAD=s3` with `UGC_S3_BUCKET=<your bucket>` uses the AWS CLI against any S3-compatible store (AWS S3, Cloudflare R2, Backblaze B2, MinIO; set `AWS_ENDPOINT_URL` for the non-AWS ones and `AWS_PROFILE` if you use one). Uploads land under `UGC_S3_PREFIX/` only and the skill hands Enhancor a 24-hour presigned link.
   - `UGC_UPLOAD=cmd` with `UGC_UPLOAD_CMD="<command>"` runs any command that takes a file path as its single argument and prints one public URL.
   - `UGC_UPLOAD=none` (the default) means packshots must have public URLs and beat repairs are off. Everything else works.

`bash ~/.claude/skills/ugc-reel/bin/enhancor.sh check` tells you at any time whether the key, staging and result downloads are in order. It is free.

## For teammates (Grace Coffee)

The skill lives in a private GitHub repo: https://github.com/rhuron923/ugc-reel (ask Ryan to add you as a collaborator).

1. **Install.** In a terminal (Git Bash on Windows):

   ```bash
   git clone https://github.com/rhuron923/ugc-reel.git ~/.claude/skills/ugc-reel
   ```

   You need Claude Code (the desktop app's Code tab or the `claude` command) and, on Windows, Git for Windows (which gives you Git Bash; https://git-scm.com/download/win). Then open Claude Code and type `/ugc-reel`. Onboarding checks your tools and offers to install ffmpeg, yt-dlp, jq, Python and whisper (Setup step 2 above); say yes. If a tool still shows as missing afterwards, close and reopen Claude Code.

   **Only editing existing videos?** Skip the Enhancor step: tell Claude "I only want to edit existing videos, skip Enhancor". Enhancor is only needed to generate new AI footage, and you can connect it later with Setup step 3.
2. **Use the shared library, don't make a new one.** Grace's brand profile, playbooks, templates and campaigns live in Ryan's OneDrive folder `UGC Library`. Once Ryan shares it with you, open it in OneDrive on the web and choose "Add shortcut to My files" so it syncs to your computer. When onboarding asks where to keep the library, give it that synced folder's path. The skill then finds `brand.md` there and skips the brand interview.
3. **Ad naming sheet.** Approving cuts for testing reads and writes the "Grace Coffee Test Name Generator" Google Sheet. You need edit access to it and the Google Sheets connector enabled in Claude.
4. **Updates.** `git -C ~/.claude/skills/ugc-reel pull` picks up changes. Don't edit the installed copy directly; send changes to Ryan or open a pull request.
5. **First edit.** Type `/ugc-reel` and say "I have an existing video to caption", then follow the Quick start above.

**If something goes wrong**

- *"no ffmpeg with libass found"*: the captions need an ffmpeg build with libass. On Windows run `winget install -e --id Gyan.FFmpeg --source winget`, then restart Claude Code. On a Mac, `brew install ffmpeg-full`.
- *Python errors or "python3 not found" on Windows*: install Python with `winget install -e --id Python.Python.3.12 --source winget`; the `python3` that ships in Windows is only a Store shortcut.
- *Commands behave strangely on Windows*: run them in **Git Bash**, not PowerShell or Command Prompt.
- *"already exists; never overwrite"*: that is on purpose. Pick a new file name or ask Claude for a new version.
- Run `bash ~/.claude/skills/ugc-reel/bin/doctor.sh` at any time to see what is installed and what is missing.

Each person's Enhancor key stays on their own machine and is never in the repo. Generation bills whichever Enhancor account that key belongs to.

## A run, stage by stage

1. Route and folder. New template from a reference, from written beats, or a re-run of a saved one. Campaigns go to `<library>/campaigns/<date - brand - product>` unless you name a folder.
2. Intake. Three questions: which product, the reference (file or link), what to highlight. Then one follow-up about elements that must survive into the prompt.
3. Breakdown (reference route only). `bin/analyze.sh` measures the reel and writes contact sheets, cut candidates and a transcript; Claude reads the frames itself and writes a short shot-by-shot breakdown.
4. Preview. The full plan: on-screen captions, timed beats, the complete prompt, which packshots are attached, and the price. Edit anything. Say `generate` when it is right.
5. Generation. One take, submitted once, polled until done, downloaded immediately.
6. QC and assembly. Frames are checked against the product rules (label facing camera, correct scale, blank wardrobe, clean hands). The take is cut and captioned straight away, flaws trimmed around where possible, and delivered with the QC notes alongside. One bad beat can be patched for about a dollar instead of re-rolling the take.
7. Save. Once you approve the result, the skill offers to save the exact prompt as a template in your library.

Re-running a saved template asks one question ("want to tweak any variables?") and changes only what you name.

## Existing footage and test-ready files

You don't always need a generated take. Give the skill a video you already have (a creator clip, a past ad, a phone video) and it writes several caption variants for it, each testing a different hook, shows you the sheet, and renders them when you say `render`. It costs nothing, since no credits are spent.

Whichever way a reel was made, once you say which cuts are approved for testing, the skill makes a 1100x1080 feed version of each one. It crops from the clean master, checks the framing on stills first, and re-burns the captions at the new size. It then files the pair in `Approved for testing/` in the campaign folder under their ad names, built the way your naming sheet builds them (linked in the brand profile under "Ad naming"; rules in `references/ad-naming.md`). The vertical and feed cuts are separate ads that differ only in `sz-9x16` / `sz-1100x1080`. Before saving, it shows you every name and any new values it needs to add to the sheet's glossary. On your OK it logs a row per ad in the generator tab and checks that the sheet's formula produces the same names. Change the size with `feed format` in your brand profile.

## The caption humanizer (optional)

Captions are written under a fixed set of creator-voice rules. On top of that you can switch on a two-pass check for the signs of AI writing (`caption_humanizer: on` in your brand profile, or just ask for "humanized variants" in a run). Pass 1 looks at words and phrasing (dashes, "not X but Y", lists of three, hype words). Pass 2 looks at the shape of the caption set (a moral-of-the-story closer, a too-tidy arc, every variant sharing one skeleton). The rules are in `references/caption-humanizer.md`, so nothing else needs installing; if you have the `humanizer` and `structural-humanizer` skills installed, the skill uses those instead. Either way it keeps every fact and claim as written and shows you the before and after.

Whether a humanized caption set actually performs better on the platform is an open question. It is off by default for that reason. Turn it on, run a few A/B variants, and decide from your own numbers.

## Concept playbooks

If you have notes on ad concepts that have worked (yours, or ones a peer brand shared), put them in `playbooks/` in your library and list them in your brand profile under "Concept playbooks". The skill reads them before writing any caption set, uses their principles and structures in your creator's voice, says which concept each reel draws on, and drops any line that breaks your claims rules. Caption variants default to a hook test: the same body, a different opener each.

## Meta bulk upload (weekly)

`bin/meta-upload.sh` turns a campaign's `Approved for testing/` folder into a sheet for Ads Manager's **Import ads in bulk**, so a week's ads go in with one import instead of one at a time. It reads Meta (read-only) and writes one local file; it never changes anything in Meta.

**Once per person**

1. Node 22.15 or newer (`node --version`).
2. Create `~/.config/ugc-reel/meta.env` (on Windows `C:\Users\<you>\.config\ugc-reel\meta.env`) with the two values Ryan shares through the password manager:

   ```
   META_ACCESS_TOKEN=<read-only token>
   META_AD_ACCOUNT_ID=1247526180638204
   ```

   The token only has `ads_read`: it can look up media IDs but cannot create, change or spend anything. Never put it in this folder or the UGC Library.

**Each week**

1. **Upload the media.** Copy the campaign's `Approved for testing/` files to a short folder such as `C:\Ads\` first (long paths upload as "untitled" or short names like `HOWONE~1.PNG`; the script matches short names, not "untitled"). **Videos:** Ads Manager › Media (https://adsmanager.facebook.com/adsmanager/media/?act=1247526180638204) › Upload; wait until each is processed. **Images and carousel cards:** upload from inside an ad (open any ad or a draft › Media › Add media › Upload), then close without saving. Images uploaded on the Media page land in the Business media library, which imports can't use ("The image you selected is not available"); the script lists any it finds there.
2. **Set up the ad set.** Create or duplicate the target ad set in Ads Manager with its budget, audience and the active-subscriber exclusion (Controls › Legal and operational custom audience exclusions). Publish it paused with one ad in it.
3. **Export one pattern ad.** Tick one ad in that ad set › Export/Import › **Export selected** (not "Export table data"). New ads copy its headline, text, link, CTA and placement groups.
4. **Build the sheet.**

   ```bash
   bash ~/.claude/skills/ugc-reel/bin/meta-upload.sh "<campaign folder>" --pattern "<the export .xlsx>"
   ```

   Or ask Claude: "make the Meta upload sheet for this campaign". It writes `meta upload <date>.xlsx` into `Approved for testing/` and lists anything it could not find (upload it and run again), ads skipped because they already exist (add `--skip "<part of the name>"` for drafts you imported earlier, which the API cannot see), and notes on any carousels.
5. **Import.** Ads Manager › Export/Import › **Import ads in bulk** › upload the sheet. The summary must say *created*, not *updated*. Then publish the drafts (they stay paused).
6. **Fix what the import can't set.** Select the new ads › Edit › creative enhancements: turn **Products** off and check the other enhancements against the pattern ad. Preview the Feed and Stories placements of each ad, then turn them on.

**How the sheet is built.** Each variant's `sz-1100x1080` and `sz-9x16` files become **one ad**, named with its `sz-1100x1080` name: the feed cut goes to feeds, in-stream, right column and search, and the 9x16 cut to Stories, Reels, Messenger and WhatsApp (WhatsApp always gets the 9x16, even when the pattern groups it with feeds). The pattern ad's copy belongs in its primary text (Body), not the Description. A variant with one size uses it everywhere. Videos get Meta's own thumbnail. Every ad is PAUSED. Files named `... - card N` become one **carousel** ad per variant, written to a separate `meta upload <date> - carousels.xlsx` (import it on its own, after the main file) as a plain carousel, not a flexible-format ad, cards in number order, built from the 1100x1080 cards (the 9x16 cards are left out); each card links to the pattern's landing page with its headline. After importing a carousel, check the card order and turn off "Show the best-performing cards first" when the cards tell a story. The sheet shows only the columns worth reviewing (names, copy, link, media IDs); the other ~600 are hidden and still import. Don't open and re-save the sheet as CSV in Excel: it turns long video IDs into rounded numbers.

## Folder layout

```
ugc-reel/
  SKILL.md                      the workflow Claude follows
  README.md                     this file
  bin/enhancor.sh               the only thing that talks to Enhancor (key, check, cost, submit, status, wait, upload)
  bin/_platform.sh              macOS / Linux / Windows differences, sourced by the helpers
  bin/doctor.sh                 tool check and installer
  bin/analyze.sh                local reference analysis
  bin/reformat.sh               feed reformat (1100x1080) with captions re-burned; also normalises existing footage
  bin/make-ass.py               caption JSON → .ass for burn-in
  bin/meta-upload.sh / .mjs     Meta bulk-import sheet from Approved for testing/ (read-only on Meta)
  bin/config.env                defaults, no secrets (overridden by ~/.config/ugc-reel/config.env)
  references/meta-ads-manager-playbook.md   Grace Coffee Meta ad standards, e-book links/copy, build steps, current status
  references/                   engine facts, brand profile template, breakdown template, assembly recipes, ad naming, caption humanizer
```

Your library (default `~/UGC Library`) holds `brand.md`, `templates/`, `packshots/`, `playbooks/` and `campaigns/`. Skill updates never touch it.

## Things worth knowing

- Every job bills your own Enhancor account and cannot be cancelled once accepted.
- Enhancor returns every clip with an audio track; the skill strips it. Reels are silent masters with burned-in captions.
- Enhancor's prices and limits were last verified on 2026-09-25 and are listed in `references/enhancor-api.md`. The `cost` field on each finished job is the record.
- Nothing in this folder is secret, so the folder is safe to share. Never put an API key in `config.env` or anywhere in it.
- Leave `enhancor.sh submit` on "ask" in your Claude Code permissions. That prompt is the credit gate.

## Attribution

The workflow is adapted from Miko's Video Ad Stack and Second-by-Second Video Breakdown SOP. The caption humanizer is adapted from blader/humanizer (MIT), NulightJens/humanizer-stack, Wikipedia's WikiProject AI Cleanup "Signs of AI writing" (CC BY-SA 4.0) and Russell et al. 2026 (StoryScope).
