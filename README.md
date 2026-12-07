# P3 Social Media Skills

A Claude Code plugin for running a high-volume European and performance car shop's social media. It includes 38 curated social media skills, a P3 Auto Works brand skill and a `/weekly-content` command.

## Install

In Claude Code:

```
/plugin marketplace add bradyGT08/P3-Auto-works-Skillset-List
/plugin install p3-social-media-skills@p3-auto-works
```

To test from a local folder instead:

```
/plugin marketplace add ./p3-social-plugin
/plugin install p3-social-media-skills@p3-auto-works
```

## Use

- `/weekly-content`: plans and writes a full week of posts. Add a focus if you like, e.g. `/weekly-content Audi 3.0T week`.
- Or just ask: "write a Reel script about a Porsche PPI" or "reply to this review." Claude picks the matching skill.
- `p3-auto-works-brand` loads first, so posts use P3's facts, voice and booking call to action.

## What's inside (39 skills)

| Area | Skills |
| --- | --- |
| P3 brand | p3-auto-works-brand |
| Foundation | brand-profile, voice-builder, audience-research, social-strategy, content-pillars |
| Planning | batch-content-plan, scheduling-and-queue, seasonal-and-moment-marketing |
| Car-shop formats | before-after-and-transformation, behind-the-scenes-and-founder, educational-content-and-how-to, social-proof-and-testimonials, talking-head-and-piece-to-camera |
| Writing | hook-writer, caption-writer, short-form-video-script, carousel-writer |
| Production | capcut, captions-and-clipping, opus-clip, canva |
| Platforms | instagram-reels-publishing, tiktok-video-publishing, youtube-shorts, facebook-strategy, facebook-groups |
| Growth | instagram-growth, tiktok-growth, social-seo, ai-search-optimization, profile-optimization |
| Engagement | reply-and-comment-writer, engagement-routine, social-selling-and-dm, crisis-and-moderation |
| Measurement | analytics-and-reporting, cross-platform-repurposing, collabs-and-cross-promotion |

`tools/` holds the integration notes (Canva, CapCut, OpusClip, WoopSocial and others) that some skills link to.

Some skills mention sibling skills that were left out of this curated set (for example the AI-image and LinkedIn skills). Those mentions are suggestions only; nothing breaks without them.

## Credits and license

The 38 social media skills and `tools/` come from [social-media-skills](https://github.com/social-media-skills/skills) by Frank Heijdenrijk, MIT License. See `LICENSE-social-media-skills`.

The P3 additions (`skills/p3-auto-works-brand`, `commands/`, this README and the manifests) are under the MIT License in `LICENSE`.
