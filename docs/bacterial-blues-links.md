# Bacterial Blues: shareable links

Microbe (microbial fuel cell) music videos and players made in August 2025.
Deployed 2026-11-14 as a public static site on Vercel (team `fronsai`, project
`bacterial-blues`). Anyone with a link can open it.

Index of everything: https://bacterial-blues.vercel.app/

Most players need a click to start, because browsers block sound until you
interact with the page.

## Videos

| Name | Link |
| --- | --- |
| Music video (press Initialize, then Play Video) | https://bacterial-blues.vercel.app/bacterial_blues_music_video.html |
| Recording (audio only, 1:38) | https://bacterial-blues.vercel.app/recording.html |

## Players

| Version | Link |
| --- | --- |
| Complete | https://bacterial-blues.vercel.app/bacterial_blues_complete.html |
| Final | https://bacterial-blues.vercel.app/bacterial_blues_final.html |
| Working | https://bacterial-blues.vercel.app/bacterial_blues_working.html |
| Enhanced (piano samples) | https://bacterial-blues.vercel.app/bacterial_blues_enhanced.html |
| Melodic (MIDI download) | https://bacterial-blues.vercel.app/bacterial_blues_melodic.html |
| Arcade Fire style | https://bacterial-blues.vercel.app/bacterial_blues_arcade_fire.html |
| Arcade Fire style v2 | https://bacterial-blues.vercel.app/bacterial_blues_arcade_fire_v2.html |
| With vocals | https://bacterial-blues.vercel.app/bacterial_blues_with_vocals.html |
| Vocal synthesis | https://bacterial-blues.vercel.app/bacterial_blues_vocal_synthesis.html |
| Synth vocals | https://bacterial-blues.vercel.app/bacterial_blues_synth_vocals.html |
| Distorted voice | https://bacterial-blues.vercel.app/bacterial_blues_distorted_voice.html |
| Simple vocal test | https://bacterial-blues.vercel.app/vocal_test_simple.html |
| Tom Waits style | https://bacterial-blues.vercel.app/create_tom_waits_song.html |
| Song builder | https://bacterial-blues.vercel.app/create_web_song.html |

## Source and redeploy

- Deployed folder: `~/repos/bacterial-blues/` (not a git repo). Redeploy with
  `vercel deploy --prod --yes --scope fronsai` from that folder. Keep it outside
  `messai-ai`: that repo's `.vercel/repo.json` makes a deploy from any of its
  subfolders target the `messai-ai` project.
- Originals: `~/repos/messai-ai/archive/2025-root-cleanup/music-experiments/`
  (`.gitignore` excludes music files, so they are not in git).
- Fixes made for the deploy, 2026-11-14:
  - Complete and Synth vocals: one bad note threw inside a scheduled callback
    and stopped the song. Each note is now guarded, so a bad note is skipped.
  - Enhanced: the piano sample URLs had no `.mp3`, and no E4 sample exists.
  - `bacterial_blues_mfc.webm` has no video track. It is an Opus audio
    recording with no duration header, so the site serves an mp3 made from it.
- The earlier private claude.ai Artifact copies are replaced by these links.
