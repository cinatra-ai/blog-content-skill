# Cinatra Blog Content Skill

The operator's guide to Cinatra's Blog Content dashboard: it walks an assistant through the project→idea→post selection chain, the draft and hero-image panes, and how a post reaches WordPress through an installed publishing agent. Packaged as its own skill so every assistant that lists it in its skill bundle resolves it from the skills catalog instead of an embedded copy.

**Install:** Install `@cinatra-ai/blog-content-skill` in your Cinatra instance. Assistants that list the `blog-content` slug in their skill bundle pick it up from the catalog.

**Usage:** The skill is mounted into assistant conversations on demand — you do not invoke it directly. It answers questions about the blog dashboard and names the exact portlets and the publishing agent's decisions.

**Configuration:** None. The skill carries no credentials and reads no settings; the dashboard extension supplies the surfaces it describes.

**Development:** Clone the repository and run `node extension-kind-gate.mjs --package-root .` to validate the manifest. The bundle lives in `skills/blog-content/`.

**Troubleshooting:** If the assistant cannot answer blog-dashboard questions, the bundle is not mounted — check that the assistant's skill bundle lists `blog-content`. If publish guidance drifts from the real steps, compare it against the description `agent_list` returns for the installed publishing agent.

## Works with

- Cinatra chat, WordPress authoring, and Drupal authoring assistant skill bundles
- The blog dashboard this skill describes, and an installed agent that publishes blog posts to WordPress

## Capabilities

- Guide the operator through the project→idea→post selection chain and the portlets it describes
- Explain the draft-editor, hero-image, and version-history panes over the selected post
- Find the publishing agent with `agent_list` and start it with the post, the version and the connected site
- Describe what the found agent's own steps do, such as a draft first and a public page only on a second decision
- Explain what to check before a re-run: the earlier run's status, the draft or post already on the site and the address on the post; a re-run may create a second draft or post, and a guard is named only where the agent's own steps show one
