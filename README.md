# Telegold - a Goldmark renderer for Telegram

> **Fork note:** this fork of [leonid-shevtsov/telegold](https://github.com/leonid-shevtsov/telegold)
> adds safe chunked rendering — splitting long Telegram messages at block
> boundaries while keeping HTML tags balanced in every chunk.

If you want to publish regular Markdown into Telegram.

## The problem

Telegram allows [posting both in Markdown and in HTML](https://core.telegram.org/bots/api#formatting-options). But here's the catch: _neither is fully functional_.

If you choose to post in Markdown, you must escape all special characters not used for formatting. This is only feasible if you hand-craft the messages specifically for Telegram - or if you fully parse and re-render them, defeating the purpose of using Markdown instead of HTML.

If you choose to post in HTML, then only a strictly limited subset of tags is allowed. Worst of all, there is no line break formatting, so you can't reuse the same HTML for web publishing without adding line breaks.

## The solution

I wanted to be able to cross-post my blog posts into Telegram, using the same source. As I already use Markdown for posts, and Go for my telegram bot, I decided to extend the [Goldmark](https://github.com/yuin/goldmark) Markdown parser with a renderer that produces Telegram-compatible HTML.

## Usage

```go
md := goldmark.New(goldmark.WithRenderer(telegold.NewRenderer()))
md.Convert(source, &buf) // just use it as usual
```

As this is simply a renderer, you can combine it with other goldmark options.

## Verifying releases

Each GitHub Release attaches deterministic `telegold-1.2.3.tar.gz` and
`telegold-1.2.3.zip` source archives, `checksums.txt`, and a
[build provenance attestation](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds)
created with [Sigstore](https://www.sigstore.dev/) keyless signing. Verify the
uploaded archive asset rather than GitHub's auto-generated `Source code` links,
which are dynamic endpoints outside the release's immutable asset set.

Verify a downloaded source archive with the [GitHub CLI](https://cli.github.com/) (2.49.0 or later):

```sh
gh release download v1.2.3 --repo jamestelfer/telegold --pattern 'telegold-1.2.3.tar.gz'
gh attestation verify telegold-1.2.3.tar.gz --repo jamestelfer/telegold \
  --signer-workflow chinmina/.github/.github/workflows/library-release.yml
```

Verify the immutable release asset attestation (GitHub CLI 2.81.0 or later):

```sh
gh release verify-asset v1.2.3 telegold-1.2.3.tar.gz --repo jamestelfer/telegold
```

---

(c) 2022 Leonid Shevtsov
