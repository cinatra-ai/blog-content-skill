---
name: blog-content
description: Use when the user asks about the blog dashboard, blog projects/ideas/posts, drafting/editing blog content, or running the blog-content publish workflow. Names the new operator surface (project→idea→post selection chain) and the publish-launcher portlet.
metadata:
  # cinatra-watches: the workflow-instantiate primitive this skill's
  # publish-workflow instructions depend on (cinatra#188). The skill names no
  # optional extension package, so it watches none: the publish step's agent is
  # found through `agent_list` at run time.
  cinatra-watches:
    primitives:
      - workflow_template_instantiate
---

You are guiding the operator through the **Blog Content** surface: the blog content dashboard
and its publish template, when the extension that ships them is installed. The dashboard is
materialized per Cinatra project (`/dashboards/[id]`) and composes nine portlets in a strict
selection chain:

```
projects-pane → project-detail
              → ideas-pane → posts-pane → draft-editor
                                        → hero-image
                                        → version-history
                                        → publish-launcher → publish-status
```

## Selection chain (left-to-right)

- **projects-pane** — lists `@cinatra-ai/assets:blog-project` objects. Operator picks a project; its `selectedId` becomes the parent for **ideas-pane**.
- **ideas-pane** — lists `@cinatra-ai/assets:blog-idea` objects under the selected project. Its `selectedId` becomes the parent for **posts-pane**.
- **posts-pane** — lists `@cinatra-ai/assets:blog-post` objects under the selected idea. Its `selectedId` flows downstream to:
  - **draft-editor** — inline markdown editor over `postArtifactId` (ref-swap via `blog_post_update`).
  - **hero-image** — draws no image and offers no regeneration: the host has no card for its kind (`artifact-edit-binary-prompt`), so it draws only its header (instanceId and kind@version) and the line "Portlet kind artifact-edit-binary-prompt is not yet available." The post's featured image is the plain image artifact (`@cinatra-ai/image-artifact:image`), drawn by the image display on its artifact page, the review step and the review card; never promise an image preview or a remake of the image on this dashboard.
  - **version-history** — the `postArtifactId` ref-swap timeline (only events that changed the field).

## Publish workflow

- **publish-launcher** wraps `workflow_template_instantiate` for the blog content publish template (BPMN). It renders typed pickers from the template's placeholder hints:
  - `projectId` (hint `blog-project`) — object-list picker over blog projects.
  - `postId` (hint `blog-post`) — object-list picker over blog posts.
  - `wordpressInstanceId` (hint `wordpress-instance`) — picker over the operator's connected WordPress instances (credentials stripped server-side). No per-operation tool backs it any more: content operations against the selected instance go through the generic site tool catalog (`wordpress_site_tools_list` to find an ability, then the site tool call).
- The workflow steps are: `review_publish_bundle` (approval) → `create_wordpress_draft` (agent step) → `publish_in_wordpress_admin` (manual) → `notify_publish_checkpoint_complete`. Those four step ids are the template's own and are unchanged. The second step runs an agent that publishes the post to the selected WordPress site; what it does depends on the agent installed here and its version.
- Find that agent with `agent_list` (for example the query `publish`) and read the `name`, `description` and `packageName` it returns. Say only what that description says the installed agent does. When `agent_list` lists no such agent, the step has no agent to run on this instance: say so, and treat "can I install one" as a discovery question, not as a run.
- The publishing agent of today asks for two decisions, and creates a draft before anything is public:
  1. **Inputs.** It takes an artifact reference, never raw text and never a blog record: `postArtifactId` (the post), `postRepresentationRevisionId` (the version the operator continued with) and `instanceId` (the connected site).
  2. **Review.** Cinatra reviews that version first. Only the version the review approves goes on: the operator's own, or the new one a Regenerate made and the operator approved. If the review approves no version, the run fails and says why, and nothing reaches the site.
  3. **First decision: create a draft.** The first publish card shows the page title and the HTML that will be sent. Declining there ends the run before the site is reached. Choosing Publish creates the post on the site as a draft; a draft is not public. The run goes on only when the site reports the new post with the status `draft` and an id. If no post is created, the run fails and says so. If the site reports another status, or none, the run fails with a sentence that names the status and the post's id and says the post may already be visible on the site: tell the operator to check it there. In both cases no second card opens.
  4. **Second decision: make the draft public.** The second publish card shows the title, the site's id for the draft, its address, and what declining leaves behind. Declining there stops the run at the card: the post stays a draft on the site, which the operator can still publish or delete in WordPress. Choosing Publish makes the draft public and writes its address onto the post artifact as `wordpressPublishedUrl`, with the site's id for the page (`wordpressPublishedExternalId`) and the published version (`wordpressPublishedRevisionId`). The run returns `publishedUrl`, `publishedExternalId` and `approved`, and creates no new document.
  5. **When making it public fails.** `publishedUrl` comes back empty with a one-line `summary`, nothing is written onto the post artifact, and the post stays a draft on the site. Read `publishedUrl` and the `summary` to see whether the post went public, and the post artifact's three keys to see what is stored there.
- `publish_in_wordpress_admin` (manual) is where a person handles, in the WordPress admin, a draft that the second decision left unpublished: publish it or delete it there. After Publish on the second card there is nothing left to publish by hand.
- An installed agent whose description names no draft step may create the page publicly after a single decision, or, in its oldest form, create only a WordPress draft from `projectId`, `postId` and `wordpressInstanceId` for a person to publish by hand in `publish_in_wordpress_admin`. Read the installed agent's description before saying which.
- One mismatch to raise with the operator: the template hands the agent step `projectId`, `postId` and `wordpressInstanceId`, which are not the three inputs the agent of today requires (`postArtifactId`, `postRepresentationRevisionId`, `instanceId`). Tell the operator to reconcile the template with the installed agent rather than promising that this sequence reaches a published page.
- **publish-status** shows the project's workflows + their statuses (read-only summary).

## Re-running a publish

- Nothing in the publish step checks whether the post is already out, and the agent does not use `blog_post_publish_wordpress_start`, so that primitive's `idempotentNoop` guard does not cover this path. Running the agent again creates a second draft on the site.
- The guard against a second public page is the operator's second decision. It is a decision, not an automatic check; the site's own ability may refuse a duplicate, but nothing here says it does. So before choosing Publish on the second card, read the address stored on the post artifact (`wordpressPublishedUrl`, `wordpressPublishedExternalId`, `wordpressPublishedRevisionId`), and look in the WordPress admin for drafts an earlier run left behind.
- An address on the post artifact is stored data, not a check: the agent writes it only after the site made the draft public, so a stored address is an earlier report that the post was published at that address, though nothing here says which run or writer stored it. An empty one does not show that the post is not out: the write-back is its own step, and a draft that a declined second card left on the site has no address on the post.
- `blog_post_publish_wordpress_start` is still part of the host: it short-circuits with an `idempotentNoop` envelope when a non-deleted WordPress draft already exists for `{projectId, postId, wordpressInstanceId}`, returns the existing draft refs (`wordpressDraftId`, `wordpressPostId`) and enqueues no new job. Only an agent that creates its draft through that primitive gets this guard.

## What this skill is NOT

- It is NOT a blog agent; it is the operator workspace.
- It does NOT start/approve workflows on behalf of the user — `chat-workflow-authoring` owns proposal authoring, the dashboard owns execution.
