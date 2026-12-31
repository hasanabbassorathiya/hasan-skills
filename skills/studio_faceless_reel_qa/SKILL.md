---
name: studio-faceless-reel-qa
description: "QA gate for faceless reels: hook, sync, voice, captions, branding and disclosure."
---

# Studio Faceless Reel QA

## Make an explainer, not a poster

- Build Instagram content as faceless explainer reels with proper audio about AI tools, AI news or new tech, and do not post text image posts that read as generated slop.

- Show a full walkthrough with changing frames, real examples and each step on screen, and reject a reel that repeats one poster frame while the voice talks.

- Match the current website look and feel in colours, type and layout, and check the reel at phone size for fit, cropping and readable text before showing it.

- Keep the hook, one clear point and a call to action, and cut any segment that repeats a point the viewer already saw.

- Check every frame for overlapping UI, text or graphics, and reject a cut where frames overlap or the script is generic filler, since Hasan reads both as slop however clean the render is.

- Put the HS logo with a small social profile handle name under it on the video, keep captions off the bottom of the frame, and use real screenshots as proof with one idea per frame instead of generic cards.

## Sync voice, language and frames

- Keep spoken language and on screen text in the same language, and rewrite the script when the source content language and the voice language differ.

- Align each spoken line with the frame it describes, watch the exported file end to end, and fix audio frame drift before asking for approval rather than approving around it.

- Use a confident and clear delivery in the cloned voice with light fillers and a slightly faster natural pace where that sounds more human, check names and terms are pronounced correctly, and regenerate a flat or mispronounced take instead of shipping it.

- Get a short voice sample approved before rendering a full reel on a new voice route or model, and inspect the voice itself when Hasan dislikes a cut, since a full render on an unapproved voice wastes the render and he approved a named sample before the next cut.

- Keep source, voice and ad labels off the video itself where Hasan directed, and put required disclosure in the caption and the platform AI or ad flag instead.

- Run the `studio_public_text_qa` gate on captions, on screen text and any referral or guide wording before the reel goes out.

## Show first, then publish and follow up

- Show Hasan the finished video before posting whenever he asks to see it first or picks edit first, and treat edit first as a hold on publishing until he approves the edited cut.

- Confirm the promised guide, link or lead magnet actually exists and opens before the reel promises it, and name where the viewer gets it.

- Test the whole funnel end to end before calling it live, with a test signup that receives the guide email in a real inbox, since a form returning success while no guide email arrives is a broken funnel Hasan will find by testing it himself.

- Design the keyword call to action around the automation plan limits Hasan is on, such as a free plan contact cap and one keyword per video, and monitor comments manually for overflow instead of promising auto replies the plan cannot send.

- Monitor comments after posting for the keyword, questions and guide requests the caption invites, check Instagram and LinkedIn together when Hasan asks, respond accordingly to each actual comment through the public text gate, and report saves, shares, guide requests and who has not replied back.

- Read the Instagram analytics dashboard and insights when engagement stays very low, check creator or content portal signup state, and base the next format or distribution change on reach and skip numbers rather than posting more of the same.

- Verify the published reel at its link and report that link, and schedule approved reels at the agreed time rather than posting a second copy.

- Treat near zero likes and comments as a distribution problem to fix alongside the cadence Hasan set, and work comments, connecting with the right audience and community growth alongside each post, with the counts reported, instead of answering flat numbers with volume alone.

- Archive or delete weak posts only smartly and with Hasan's approval or his in app step named, and never claim a post was removed until that is confirmed where it was published.

- Record each content test as an experiment with its hypothesis, metric and verdict date, and change or kill the format on the numbers instead of repeating a format that stays flat.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for publishing reels and reading comments and insights.

- [Composio](~/workspace/custom-connectors/custom.composio/CONNECTOR.md) for the connected social accounts behind scheduling and comment checks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Storyboard each spoken line beside its frame before rendering, so sync and walkthrough gaps show on paper instead of in the export.

- Keep a short approved example reel as the quality bar and compare every new cut against it for motion, sync and fit.
