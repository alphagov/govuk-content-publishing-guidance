---
layout: landing-page
sectionKey: Formatting content
eleventyNavigation:
  parent: Text formatting
title: Headings
description: Add headings to GOV.UK content with Govspeak Markdown code.
lastUpdated:
---

Use hashtags (##) for headings.

For example:

```
## This is a heading level 2 (H2)

### This is a heading level 3 (H3)

#### This is a heading level 4 (H4)
```
Do not use bold text instead of hashtags. This is inaccessible because a screen reader will not recognise it as a header.

There's no need to use this code in the page title and summary. They are styled automatically.

See the section about headings in the [content structuring guidance](/writing-to-gov-uk-standards/writing-guidelines/clear-structure/) for more help with writing headings.

## Use the right heading level

Each page title is an H1 (heading level 1), so start at H2 and do not use H1 in your content.

Do not skip heading levels when moving from a higher level to a lower level, for example from H2 to H4. Screen reader users may navigate using a list of headings. A missed heading level can make this confusing.

This means an H2 needs to come before an H3 and an H3 needs to come before an H4.

## If you’re creating a HTML attachment 

H2s and H3s will be numbered automatically once the attachment is published. For example, if you use these headings: 

``` 
## Apples

### Red apples

### Green apples

## Oranges
``` 

They will turn into: 

``` 
1. Apples

1.1 Red apples

1.2 Green apples

2. Oranges
``` 

If you do not want numbering or you want to number headings in your own way, tick the ‘Use manually numbered headings’ box when you’re editing the attachment. 

Only H2s will show in the ‘Contents’ sidebar of the attachment. 