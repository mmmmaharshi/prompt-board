# Prompt Board

A collection of AI-prompt tweets, saved and rendered as a static board. The repo holds a JSON data file and a page that renders it; an agent maintains the data.

## Language

**Entry**:
One saved **Tweet** in `tweets.json`: its URL, author, text, **Category**, **Tag** list and the date it was added.
_Avoid_: Bookmark, item

**Tweet**:
A post from X, identified by its URL. The source material for an **Entry**.
_Avoid_: Post, link

**Category**:
The goal of the prompt in a **Tweet** — what it is trying to accomplish, not that it is a prompt (for example Code quality, Research, Writing). Every **Entry** here is a prompt, so 'Prompt engineering' is never a category. Rendered as a section and a filter chip.
_Avoid_: Topic, label, bucket, Prompt engineering

**Tag**:
A free-form keyword naming something specific a **Tweet** mentions (for example tool-use, memory). An **Entry** has zero or more. A **Tag** says what a tweet mentions; a **Category** says what kind of tweet it is.
_Avoid_: Label, keyword