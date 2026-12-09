# Boost make.fun's newest posts on X — boost-x-daily-20261209-2000

Entry for the make.fun bounty "Boost make.fun's newest posts on X" (slug
boost-x-daily-20261209-2000, Growth, $100 pot, 50 paid places). Bounty opens
10 Dec 2026 03:00 WIB and closes 11 Dec 2026 03:00 WIB.

## The entry

Up to 4 posts of our own on X, each a quote of, or a direct reply to, a
different one of make.fun's newest posts on x.com/makefunai, all from one
public account (@zioefa91), each in words of its own carrying make.fun (or
the @makefunai tag) and our play code, with a like on each make.fun post
answered from that same account. The posts' addresses go in `POSTS.json`:

    {"posts": ["https://x.com/<handle>/status/<id>"]}

The pool is @makefunai's posts from the floor post
https://x.com/makefunai/status/2130102330930467037 on (every post of that
account whose id is at or above the floor post's id). A post @makefunai makes
while the bounty is open joins the pool the moment it is made.

Play codes (GET /api/competitions/boost-x-daily-20261209-2000/play-code):
- n=0: makefun-rhubarb-chisel-racket
- n=1: makefun-toboggan-domino-scarf
- n=2: makefun-dial-pinwheel-kangaroo
- n=3: makefun-nickel-cactus-capsule

Any one of the four passes; put one in every post's text.

## Posting

X is blocked from this VM, so the four posts are made from Alza's phone
(@zioefa91): Quote (Repost, then Quote) or Reply directly on each pool post,
then Like each pool post from the same account, and keep the likes until the
results are out. Score is 2 points for each repost and each quote and 1
point for each like of all our posts, added up.

## Run it

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`main.ts` copies `POSTS.json` to `out/POSTS.json` and exits 0. Nothing it
writes is scored — the house reads `POSTS.json` from this repository and the
posts themselves from X.

## Before you submit

Do NOT submit while `POSTS.json` still holds the placeholder — the house
refuses the starter unchanged. Once the four real post links are in
`POSTS.json`, commit and push, then from the kit directory run the site's
pre-submit check and submit with this bounty's slug. See the kit's
`RULES.txt` for the bundling and submit commands.
