---
layout: docs
title: Create a custom 404 page for your GitHub Pages site
description: Show visitors a helpful page when a link leads somewhere that doesn't exist.
---

## Overview

A 404 page is shown when someone visits a URL your site cannot find. GitHub Pages looks for a file named `404.html` in the published site and uses it as the not-found page.

Keep the page in the same style as the rest of your site, explain what happened, and give visitors a clear way back.

## Create the page

1. Open the repository that publishes your GitHub Pages site.
2. Find the publishing source configured in the repository's Pages settings.
3. Add a file named `404.html` at the root of that source.

## Write the page

Add regular HTML for the message and any links you want to show. For example, a small page can direct people back to your home page:

```html
<!doctype html>
<html lang="en">
  <meta charset="utf-8">
  <title>Page not found</title>
  <h1>Page not found</h1>
  <p>The page may have moved or no longer exists.</p>
  <a href="/">Go to the home page</a>
</html>
```

If your site is built with Jekyll, you can also create a `404.md` file. Set its permalink so the generated page is written to the expected URL:

```yaml
---
permalink: /404.html
---
```

Then write the page content below the front matter:

```markdown
# Page not found

The page may have moved or no longer exists.
```

> **Tip:** Use links that work from your site's base path. A root-relative link like `/` returns to the domain root.

## Publish and test

1. Commit the new page to the branch used by GitHub Pages.
2. Wait for the Pages deployment to finish.
3. Visit a URL on your site that you know does not exist.

The missing URL should display your custom page. Check the deployment source if you still see a generic error page.

## Troubleshooting

- Confirm that the file is named exactly `404.html` and is at the root of the published output.
- For a Jekyll Markdown page, check that the front matter sets `permalink: /404.html`.
- Allow a few minutes for a new deployment, then try the missing URL again.
