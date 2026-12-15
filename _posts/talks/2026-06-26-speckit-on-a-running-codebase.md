---
layout: post
title: "Spec-Kit on a running codebase"
comments: true
category: talk
description: "A field report on driving GitHub Spec-Kit + Claude through spec → plan → tasks → implementation on an existing production codebase."
---

An internal engineering talk, given with a colleague, about a sizeable integration built in about three and a half weeks in mid-2026 by driving [GitHub Spec-Kit](https://github.com/github/spec-kit) plus Claude through the full `specify → clarify → plan → tasks → analyze → implement` loop, instead of writing the feature by hand.

It covers the whole loop: ratifying a project constitution before a single feature line exists, pairing on spec and clarify to turn ambiguity into recorded decisions, letting the plan derive the architecture and check itself against the constitution, slicing work vertically, and implementing slice by slice behind a manual review gate. The honest part is the cost: review replaced writing as the bottleneck, and "done" pulled a lot more supporting work behind it than expected.

That project became the pilot proof of concept for what came after: the foundation for an internal "agent software factory", a shared, spec-kit-based way of working that more teams then adopted into one common tool.

<p><a href="/public/files/bocato-speckit-slides.pdf" target="_blank" rel="noopener">Download the slides (PDF)</a></p>

<iframe src="/public/files/bocato-speckit-slides.pdf" width="100%" height="600" style="border:1px solid #CCC; max-width: 100%;"></iframe>
