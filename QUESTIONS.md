# Questions for Human

## [Q1] What is the distribution strategy -- DMG downloads, Homebrew, Mac App Store, or all three?
Status: OPEN
Priority: HIGH
Context: The Quick Start path is the single biggest conversion driver. If users can `brew install axel` and be running in 30 seconds, adoption will be dramatically higher than requiring Xcode to build from source.

## [Q2] Is there a demo video or GIF showing the multi-agent workflow?
Status: OPEN
Priority: HIGH
Context: The README needs a visual. A 30-second GIF of creating a task, spinning up 3 agents in worktrees, and approving permissions from the inbox would be the single highest-ROI marketing asset. Also: the current README image has wrong alt text ("Surfpool is the best place to train before surfing Solana" -- wrong project!).

## [Q3] What is the monetization plan -- open source forever, freemium, or team/enterprise licensing?
Status: OPEN
Priority: HIGH
Context: The sync feature (Automerge + Supabase) and team/organization models in the codebase suggest a collaboration layer. If "free for solo, paid for teams" -- README should hint at that. If "grow community first" -- emphasize open source more.

## [Q4] Should the iOS and visionOS targets be highlighted or hidden?
Status: OPEN
Priority: MEDIUM
Context: There is substantial code for both (65K lines for iOS, visionOS with spatial computing views). If they're not ready for users, promoting them hurts credibility. If they're close, they're a massive differentiator -- managing AI agents from your phone or Vision Pro.

## [Q5] What is the relationship between this repo (axel-app) and the CLI repo (txtx/axel)?
Status: OPEN
Priority: MEDIUM
Context: Users need to understand whether they install just the app (which bundles the CLI), just the CLI, or both. The current README is unclear on this. Clear separation and linking between the two repos matters for discoverability.
