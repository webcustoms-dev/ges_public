# How GES organizes public topics

The [homepage](README.md#topics) lists subjects. Each subject gets a folder in `topics/` and a README that someone can read or discuss in an AI chat on its own. Articles have individual addresses in `articles/` so they can appear under more than one subject without duplicating the text.

## Adding a topic

1. Give the subject a short, stable folder name, such as [ai-accountability](topics/ai-accountability/). Use the subject for the folder name and the specific argument for the article title.
2. Write the topic README around a central question. Include the key facts, the competing views, a concrete example, source links and a question readers can ask their AI assistant. Use full public URLs within the topic so the links also work in the plain-text copy.
3. Add the topic to the homepage. Link its title to the folder and its featured article to the individual file.
4. Verify that the folder, Markdown and any linked wiki pages are readable without signing in. Keep private records out of the public repository.

## Adding another article

Give each article its own Markdown file and add a dated entry to the relevant topic page. Keep existing paths stable so earlier links still open the discussion a reader received. A new response on the same subject belongs alongside the earlier responses.
