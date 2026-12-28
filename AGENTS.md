# alanone.github.io: notes for agents

README.md says what's served from where, how to write a post and how to preview. This repo is public. Keep passwords, private addresses and personal details out of it, commit messages included.

## Before you push

Every push to `main` publishes the whole site.

- **`takefive/` is generated.** Never edit it here, the takefive repo publishes it.
- **Links between posts** use Hugo's `{{< relref "other-post.md" >}}`. A link like `/posts/other-post/` breaks,
  because the blog lives under `/undefined-behavior/`.
- **A post dated in the future is left out without an error** (`buildFuture = false`). Check the date if a
  new post doesn't show up. Drafts are left out too.
- **Keep `baseURL` in lowercase.** With capitals in it, every canonical link and sitemap entry pointed to a
  different address than the one search engines knew, and the sitemap wasn't read for a week.
- **New top-level files are published as they are,** except the ones the workflow's `rsync` line leaves out.

## Adding a site

Add a folder here. Don't turn on Pages in another repo with the same name as a folder here, since both would
claim the same address.
