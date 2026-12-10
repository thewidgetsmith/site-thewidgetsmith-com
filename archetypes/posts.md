---
{{- $name := replaceRE `^\d{4}-?\d{2}-?\d{2}-` "" .File.ContentBaseName }}
title: "{{ replace $name "-" " " | title }}"
date: {{ .Date }}
description: "A concise summary of the post for search results and preview text."
slug: "{{ $name }}"
categories: []
tags: []
series: []
author: ["The Widgetsmith"]
# PaperMod options
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
disableHLJS: false
disableShare: false
hideSummary: false
searchHidden: false
cover:
  image: "images/posts/{{ $name }}-cover.png" # Images go in static/images/posts/
  alt: ""
  caption: ""
  relative: false
---

## Overview

<!-- What this post covers and why -->

## Details

<!-- The work itself: steps, code, findings -->

## What I Learned

<!-- Takeaways, gotchas, next steps -->

## Resources

<!-- Links to docs, repos, or related posts -->
