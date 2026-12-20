---
name: blog-content
description: Use when the user asks about the blog dashboard, blog projects/ideas/posts, drafting/editing blog content, or publishing a blog post to WordPress. Names the operator surface (project→idea→post selection chain) and how a post is published through an installed publishing agent.
---

You are guiding the operator through the **Blog Content** surface: the blog dashboard, when it
is installed, and publishing a post through an agent. The dashboard is materialized per
Cinatra project (`/dashboards/[id]`) and composes its portlets in a strict selection chain:

```
projects-pane → project-detail
              → ideas-pane → posts-pane → draft-editor
                                        → hero-image
                                        → version-history
```

## Selection chain (left-to-right)

- **projects-pane** — lists `@cinatra-ai/assets:blog-project` objects. Operator picks a project; its `selectedId` becomes the parent for **ideas-pane**.
- **ideas-pane** — lists `@cinatra-ai/assets:blog-idea` objects under the selected project. Its `selectedId` becomes the parent for **posts-pane**.
- **posts-pane** — lists `@cinatra-ai/assets:blog-post` objects under the selected idea. Its `selectedId` flows downstream to:
  - **draft-editor** — inline markdown editor over `postArtifactId` (ref-swap via `blog_post_update`).
  - **hero-image** — draws no image and offers no regeneration: the host has no card for its kind (`artifact-edit-binary-prompt`), so it draws only its header (instanceId and kind@version) and the line "Portlet kind artifact-edit-binary-prompt is not yet available." The post's featured image is the plain image artifact (`@cinatra-ai/image-artifact:image`), drawn by the image display on its artifact page, the review step and the review card; never promise an image preview or a remake of the image on this dashboard.
  - **version-history** — the `postArtifactId` ref-swap timeline (only events that changed the field).

## Publishing a post

- A post is published by an agent run, not by this dashboard. Find the agent with `agent_list` (for example the query `publish`) and pick the one whose `description` says it publishes a blog post to WordPress. Dispatch it with `agent_run` and the `packageName` that `agent_list` returned; never write a package name from memory. Say only what that description says the installed agent does.
- When `agent_list` lists no such agent, no agent can publish a post on this instance: say so, and treat "can I install one" as a discovery question, not as a run.
- Content operations against a connected WordPress site go through the generic site tool catalog (`wordpress_site_tools_list` to find an ability, then the site tool call), not through a per-operation tool.
- The publishing agent of today asks for two decisions, and creates a draft before anything is public:
  1. **Inputs.** It takes an artifact reference, never raw text and never a blog record: `postArtifactId` (the post), `postRepresentationRevisionId` (the version the operator continued with) and `instanceId` (the connected site). If more than one WordPress site is connected and the operator did not say which, ask.
  2. **Review.** Cinatra reviews that version first. Only the version the review approves goes on: the operator's own, or the new one a Regenerate made and the operator approved. If the review approves no version, the run fails and says why, and nothing reaches the site.
  3. **First decision: create a draft.** The first publish card shows the page title and the HTML that will be sent. Declining there ends the run before the site is reached. Choosing Publish creates the post on the site as a draft; a draft is not public. The run goes on only when the site reports the new post with the status `draft` and an id. If no post is created, the run fails and says so. If the site reports another status, or none, the run fails with a sentence that names the status and the post's id and says the post may already be visible on the site: tell the operator to check it there. In both cases no second card opens.
  4. **Second decision: make the draft public.** The second publish card shows the title, the site's id for the draft, its address, and what declining leaves behind. Declining there stops the run at the card: the post stays a draft on the site, which the operator can still publish or delete in the WordPress admin. Choosing Publish makes the draft public and writes its address onto the post artifact as `wordpressPublishedUrl`, with the site's id for the page (`wordpressPublishedExternalId`) and the published version (`wordpressPublishedRevisionId`). The run returns `publishedUrl`, `publishedExternalId` and `approved`, and creates no new document.
  5. **When making it public fails.** `publishedUrl` comes back empty with a one-line `summary`, nothing is written onto the post artifact, and the post stays a draft on the site. Read `publishedUrl` and the `summary` to see whether the post went public, and the post artifact's three keys to see what is stored there.
- An installed agent whose description names no draft step may create the page publicly after a single decision, or, in its oldest form, create only a WordPress draft for a person to publish by hand in the WordPress admin. Read the installed agent's description before saying which.

## Re-running a publish

- What a re-run does depends on the steps of the agent you found. Read them through the tools: the `description` that `agent_list` returns and, where you can call it, `agent_get` with the `id` that `agent_list` returned. Say that a guard against a duplicate exists only where those steps show one.
- Before re-running, check the earlier run: its status with `agent_run_get` when its runId is known, and what is already on the site: the address stored on the post artifact (`wordpressPublishedUrl`, `wordpressPublishedExternalId`, `wordpressPublishedRevisionId`) and the existing draft or post in the WordPress admin.
- A re-run may create a second draft or a second post on the site. Every write to the outside system still asks the person to confirm it on a card; that confirmation is the person's decision, not an automatic duplicate check. The site's own ability may refuse a duplicate, but nothing here says it does.
- For the draft-then-publish agent described above: nothing in its steps checks whether the post is already out, so running it again creates a second draft, and its second decision is where the person decides whether a second public page is made. An agent that publishes after one decision has no draft step and no second decision: its one decision is the only point before a second public page.
- An address on the post artifact is stored data, not a check. The draft-then-publish agent writes it only after the site made the draft public, so a stored address is an earlier report that the post was published at that address, though nothing here says which run or writer stored it. An empty one does not show that the post is not out: the write-back is its own step, and a draft that a declined second decision left on the site has no address on the post.
- `blog_post_publish_wordpress_start` is still part of the host: it short-circuits with an `idempotentNoop` envelope when a non-deleted WordPress draft already exists for `{projectId, postId, wordpressInstanceId}`, returns the existing draft refs (`wordpressDraftId`, `wordpressPostId`) and enqueues no new job. Only an agent whose steps create the draft through that primitive gets this guard; the draft-then-publish agent described above does not use it.

## What this skill is NOT

- It is NOT a blog agent; it is the operator workspace.
- It does NOT make the publish decisions for the operator: the publishing agent's cards ask the operator, and only the operator answers them.
