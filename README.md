# nanocap documentation

The user-facing documentation and tutorials for **nanocap**, a Rust-native
distributed runtime. Built with [Mintlify](https://mintlify.com).

## Structure

| Section | Files | Covers |
| ------- | ----- | ------ |
| Getting started | `index.mdx`, `quickstart.mdx` | What nanocap is; run a showcase in Docker. |
| Guides | `guides/setup.mdx`, `guides/concepts.mdx`, `guides/define-jobs.mdx`, `guides/deploy-jobs.mdx` | Set up the toolchain, the mental model, define a dataflow job, deploy it across processes. |
| Tutorials | `tutorials/overview.mdx`, `tutorials/word-count.mdx`, `tutorials/risk-scoring.mdx`, `tutorials/mnist.mdx` | Detailed walkthroughs of the three end-to-end showcases. |

Navigation lives in `docs.json`.

The content is grounded in the repository's runnable showcases
(`nanocap-e2e-docker`, `nanocap-e2e-risk`, `nanocap-e2e-mnist`) and the
`nanocap/` Cargo workspace — every documented API is exercised by a passing
end-to-end test.

## Preview locally

```bash
npm i -g mint    # the Mintlify CLI
mint dev         # run from this folder (where docs.json lives) → http://localhost:3000
```

## Publish

Install the Mintlify GitHub app from your
[dashboard](https://dashboard.mintlify.com) to auto-deploy on push to the default
branch.

## Editing conventions

- Pages are MDX with YAML frontmatter (`title`, `description`).
- Sentence case for headings; active voice and second person ("you").
- Code formatting for file names, commands, paths, and crate/symbol names.
- Keep claims grounded in what the showcases prove; mark designed-but-unwired
  capabilities explicitly (see the "Scope" sections in each tutorial).
