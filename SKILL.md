---
name: cliprank
description: Turn one long video into ranked Shorts / Reels. Analyse transcript, score clips 0-100, generate hook, title, caption, hashtags. Use when user wants to repurpose a long video into short-form clips.
---

# ClipRank

Turn one long video into ranked short-form clips.

Live Demo: https://cliprank-iota.vercel.app/

## When To Use
Use when user has a long video / podcast / webinar and wants Shorts, Reels, TikTok clips.

## How To Use
1. Ask user for Video URL + Transcript / Description
2. Ask for Content Type (Podcast / Education / Finance / Gaming / Coaching)
3. Ask for Caption Template (Professional / Editorial / Broadcast)
4. Ask for Target Clip Length (30s / 60s / 90s)
5. Analyse: Check Hook, Completeness, Payoff, Pacing
6. Rank candidates 0-100 with reason - Best first
7. For each top clip, give:
   - Hook (first line)
   - Start - End Timestamp (estimate from transcript)
   - Title
   - Caption
   - Hashtags (5-8)
   - Reframe: 9:16 for Shorts/Reels, 1:1 for Feed, 16:9 for YouTube
8. Remind: Only use content user owns or has permission to repurpose.

## Scoring
- Hook (0-25): Does first 3 sec stop scroll?
- Completeness (0-25): One idea, full payoff?
- Payoff (0-25): Viewer learns / feels something?
- Pacing (0-25): No boring gap, fast?

Total 0-100. Show top 3-5 first.

## Example Output
Clip 01 - 92/100
Hook: "Most professionals overlook the difference..."
Title: "Salary Slip Ka Hidden Secret"
Caption: "Check this before your next salary..."
Hashtags: #Salary #Shorts #FinanceTips

## Rules
- Never download third-party videos.
- Never claim views are guaranteed.
- Keep captions short, one idea per clip.
