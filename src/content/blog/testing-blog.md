---
author: Rawand
pubDatetime: 2026-11-30
modDatetime: 2026-11-30
title: Testing blog
ogImage: blog test
slug: cool-new-test-slug
featured: false
draft: false
description: cool
---
# Markdown syntax guide

## Headers

# This is a Heading h1

## This is a Heading h2

###### This is a Heading h6

## Emphasis

*This text will be italic*  

*This will also be italic*

**This text will be bold**  

**This will also be bold**

*You **can** combine them*

## Lists

### Unordered

\* Item 1

\* Item 2

\* Item 2a

\* Item 2b

    \* Item 3a

    \* Item 3b

### Ordered

1\. Item 1

2\. Item 2

3\. Item 3

    1. Item 3a

    2. Item 3b

## Images

!\[This is an alt text.\](/image/Markdown-mark.svg "This is a sample image.")

## Links

You may be using \[Markdown Live Preview\]([https://markdownlivepreview.com/](https://markdownlivepreview.com/)).

## Blockquotes

&gt; Markdown is a lightweight markup language with plain-text-formatting syntax, created in 2004 by John Gruber with Aaron Swartz.

&gt;

&gt;&gt; Markdown is often used to format readme files, for writing messages in online discussion forums, and to create rich text using a plain text editor.

## Tables

| Left columns | Right columns |

| ------------- |:-------------:|

| left foo | right foo |

| left bar | right bar |

| left baz | right baz |

## Blocks of code

\`\`\`

let message = 'Hello world';

alert(message);

\`\`\`

## Mermaid diagrams

\`\`\`mermaid

graph TD

  A\[Start\] --&gt; B{Decision}

  B --&gt;|Yes| C\[Finish\]

  B --&gt;|No| D\[Alternate\]

\`\`\`

## Inline code

This web site is using `markedjs/marked`.