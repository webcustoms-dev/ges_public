# How GES organizes public topics

The [homepage](README.md#topics) lists subjects. Each subject gets a folder in `topics/` and a README that someone can read or discuss in an AI chat on its own. Articles have individual addresses in `articles/` so they can appear under more than one subject without duplicating the text.

## Adding a topic

1. Give the subject a short, stable folder name, such as [ai-accountability](https://github.com/webcustoms-dev/ges_public/blob/main/topics/ai-accountability/README.md). Use the subject for the folder name and the specific argument for the article title.
2. Write the topic README around a central question. Include the key facts, the competing views, a concrete example, source links and a question readers can ask their AI assistant. Use full public URLs within the topic so the links also work in the plain-text copy.
3. Add the topic to the homepage. Link the topic to its README file and the featured article to its published HTML page. Share the HTML URL with readers and AI assistants. GitHub restricts automated access to folder pages.
4. Verify the topic README, HTML, plain text and linked wiki pages without signing in. Keep private records out of the public repository.

## Adding another article

Give each article its own Markdown file and add a dated entry to the relevant topic page. Keep existing paths stable so earlier links still open the discussion a reader received. A new response on the same subject belongs alongside the earlier responses.

## Publishing an article for readers and AI assistants

1. Put the complete public text, source links and discussion questions in a Markdown file under `articles/`. Use absolute URLs for external links.
2. Copy the root [HTML template](ai-accountability.html) and [plain-text template](ai-accountability.txt) to files named for the new article. Change the title, description, topic, source URL, plain-text path, permalink and both `include_relative` paths. Each template should load the same Markdown file. Keep the shared [research request](_includes/ai-research.txt) at the start of the text template. Replace the article-specific questions and GitHub source link below it for each new publication.
3. GitHub Pages builds from the root of `main`. The site index picks up pages with a `topic` field. Check the Pages deployment and open both public links. Verify that **Copy article for AI** and the plain-text file start with the research request and include the complete article with all public source links.
4. Add the article links to the topic and homepage. Keep earlier URLs stable. The HTML and text versions will update together when the Markdown source changes.
