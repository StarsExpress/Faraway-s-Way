<!-- Contour: this file is yours. It overrides the shipped examples in the
skill's references/FORMATS.md. The examples below are this repository's own. -->

## Commit

```
docs(notes): added KV cache & Softmax saturation notes.

What: added a KV cache section to the Transformers page and a Softmax
saturation note explaining why the max subtraction matters.
Verification: `hugo --gc --minify` rebuilt without warnings and
/notes/transformers/ typeset both math blocks in the browser.
```

A commit body carries `What` and `Verification`; the pull request below adds
`Why`, because the reason belongs in the review discussion rather than the
history. Every subject, title, paragraph, quote and bullet ends with a full
stop, because `add_period` requires it — the subject above closes the sentence
it opens.

An agent signs with its own address at the end of the commit body:

```
Co-authored-by: DeepSeek Harness <noreply@deepseek.com>
```

`commits.agents` lists the addresses allowed to sign, so any other address fails
`contour check` with `the co-author is not one of commits.agents`. A pull
request body carries the same trailer, because `prs.agent_coauthor` is `allow`.

Scopes name the part of the site that moved: `notes`, `resume`,
`linesshines`, `monkeyjob`, `skyhorse`, `faraway-life`, `plugins`, `theme`, `deploy`.
Omit the scope for repository-wide changes such as this policy.

## Merge commit

```
Merged PR #44 into main.
```

The landing message follows `merges.message_subject` in
`.contour/policy.toml` and needs no body, because `message_body_required` is
empty. Pass it to GitHub yourself so wording stays under this repository's control:

```
gh pr merge 5 --merge --subject "Merged PR #5 into main."
```

## Pull request

```
docs(notes): added KV cache & Softmax saturation notes.

### Why

The Transformers notes stopped at attention and never covered how the decoder
avoids recomputing the past, so the section had no follow-up.

### What

- Added a KV cache section with the memory/bandwidth tradeoff worked out.
- Added a Softmax saturation note explaining why the max subtraction matters.

### Verification

- `hugo --gc --minify` rebuilt without warnings.
- `/notes/transformers/` renders both math blocks in the browser.

```

The title is the commit subject and ends with a full stop, as do every
paragraph and bullet in `prs.body_sections` — `Why`, `What` and `Verification`
(the tests run and what they returned). There is no `Risk` section, and a
heading with nothing under it fails `contour check --as pr`.

## Branch names

```
main
chore/contour-setup
docs/kv-cache-notes
feat/skyhorse-gallery
fix/resume-pdf-link
```

`{type}` comes from `branch.types`, `{slug}` is lowercase, hyphenated, at most
five words, and says what changed rather than repeating the title.
