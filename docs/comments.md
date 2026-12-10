<!--
# Copyright 2022, 2026 IBM Inc. All rights reserved
# SPDX-License-Identifier: Apache2.0
# Last updated: 2026-12-10
-->

# Comments

In any supported file types, you can use `<hidden>` tags to enter comments that are always stripped out of the downstream files.

## Markdown

You can use HTML-style comments (<code>&lt;!-- ... --&gt;</code>) in your markdown files. You can choose whether to include the comments in the output when you configure the [locations file](setup.md). 


In cases where there are specific comments you do not want removed, even when `location_comments` remain `off`, you can add `ME_ignore` to a comment to keep it in the output.

![example in a comment](images/me-ignore-comment.png)

## YAML

You can use valid YAML comments that start with `#`, though they are not affected by the `location_comments` setting. 

However, if you also use valid tag keys in a YAML file, because of the way that YAML is processed in Python, these comments are always stripped out of the downstream files, regardless of the value set for `location_comments`.
