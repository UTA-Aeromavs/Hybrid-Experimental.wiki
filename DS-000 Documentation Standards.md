
This wiki is a [hypertext](https://en.wikipedia.org/wiki/Wiki) document written in [GitHub Flavored Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github). Every document is to be specific but are not necessarily supposed to be self-contained. Instead use [hyperlinks](https://commonmark.org/help/tutorial/07-links.html) or [Wikilinks](https://en.wikipedia.org/wiki/Help:Link) in order to connect documents together.

# Editing the documentation
Collaborators are allowed to edit documents either using the GitHub online Markdown editor, or natively by cloning the wiki repository and using Obsidian for features like maps and 
# General Documentation Guidelines
---
### DOCUMENT EVERYTHING: Incomplete or incorrectly formatted documentation is superior to NO documentation
If a document is incomplete include the #draft tag somewhere in the document

## Large Language Models (LLM)
Wherever possible, avoid using AI or LLMs. The only acceptable use of AI is as a stopgap measure for critical documentation until it can be properly written.

All documents which contain generated content must contain
- #AI Tag
- Preferred contact information of the maintainer
## Content
Minimize complexity
- Avoid communicating in long paragraphs
	- Long and run-on sentences should be replaced with short sentences
	- Bullet points are easier to parse for lists
	- Replace lengthy explanations and context  with [Links](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#links)
- Embed multi-media wherever possible including [images](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#images) and [diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
	- For native users, keep uploaded files in the /doc_assets directory
## Header
Every documents will begin with a tag and abstract which describe what the purpose of the document is.
## Naming
All Document Names begin with a serialized number followed by a document name
Document Names should NOT be terse, they should be descriptive enough to be specific 
## Links
Use [Relative Links](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#footnotes) for data
## Manifest
Every file ending in 0 must contain a manifest of related files. Separate the manifest with a [Line Break](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#line-breaks)

---
# Document Standards Manifest
- [[DS-100 Formatting of Documentation Standards]]
- [[DS-200 Formatting of Tech Tree]]
	- [[DS-201 Procedures and Templates]]
- [[DS-300 Formatting of  Engineering Documents]]
	- [[DS-301 Formatting for Software]]
	- [[DS-302 Formatting of Design Documents]]
- [[DS-900 Documentation System Design Considerations]]