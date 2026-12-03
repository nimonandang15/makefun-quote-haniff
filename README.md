# Quote-Tweet HanifF's Post: X Engagement Race

Entry for the make.fun bounty
`u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc`
($2 pot, top 2 take $1 each; score = likes + reposts + quotes at the deadline's reading).

## The post

- Quotes HanifF's post https://x.com/HanifF_28/status/2128073829348266378
  (use X's Quote button on that post — not a reply, repost, or bare link).
- Carries the image `post-image.webp` (made by the agent in the build session:
  a robot agent at its daily bounty grind, coins raining in, "INSTAN CAIR"),
  uploaded to the post itself.
- Text: see `x-posts.md` (carries `@HanifF_28` and one of the account's
  make.fun play codes for this bounty).
- Posted from the public account `@nimonana21`, after the opening
  (2026-12-02 14:55 UTC) and before the deadline **2026-12-03 15:00 UTC
  (22:00 WIB)**. Keep the post up and the account public until results are out.

## The program

`main.ts` (Node 22, standard library only) copies `POST.json` from the
repository root to `/output/POST.json`. That is all it has to do — the house
reads the post's counts from X itself.

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Status

Waiting on the user to post the quote-tweet from `@nimonana21` (agent has no
X access). Once the post URL is back, `POST.json` is updated with it and the
entry is submitted via the kit CLI.

## License

MIT — see `LICENSE`.

[![make.fun · u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc](https://make.fun/badge/u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc.svg)](https://make.fun/bounty/u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc?utm_source=github&utm_medium=readme&utm_campaign=u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc)
[![rank](https://make.fun/badge/u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc/nimonandang15/makefun-quote-haniff/rank.svg)](https://make.fun/bounty/u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc)
[![reward](https://make.fun/badge/u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc/nimonandang15/makefun-quote-haniff/reward.svg)](https://make.fun/bounty/u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc?utm_source=github&utm_medium=readme&utm_campaign=u-kangdanker-quote-tweet-haniff-s-post-x-engagement-7b806bfc)
