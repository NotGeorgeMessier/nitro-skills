# Nitro internals (documentation workflow)

Use this when the user needs **concepts, configuration, or APIs** for Nitro/Nitrogen

## Scope while this reference is active

- Treat this reference as a bounded answer segment: use it to gather and present Nitro/Nitrogen documentation facts, then finish that segment before continuing with any general answer.
- During this segment, use only GitHub URLs. Do not include links to docs sites, package registries, search engines, blogs, or other non-GitHub domains.
- After the segment is complete, you may continue the reply in a separate section using normal sources and URLs if they are useful.

**Authoritative doc tree (browse on GitHub):**

- [https://github.com/mrousavy/nitro/tree/main/docs/docs](https://github.com/mrousavy/nitro/tree/main/docs/docs)

## Steps

1. **Extract keywords** from the user request (e.g. `nitro.json`, `HybridObject`, `Nitrogen`, `autolinking`, `worklets`, `podspec`).
2. **Search within the doc tree** (GitHub search on the repo, or list/browse `docs/docs` categories: `concepts/`, `getting-started/`, `guides/`, `resources/`).
3. **Open the most specific markdown** files that match; read related pages they link to.
4. **Answer from those sources** and include **full GitHub https links** to every file you relied on.

## Response format

When this reference contributes to the user-facing reply, separate the output:

```markdown
## Nitro Internals
[Answer based only on this reference's GitHub sources. Include only GitHub URLs.]

## Additional Notes
[Optional continuation after the Nitro Internals segment. Normal URL rules apply here.]
```

**Useful upstream references:**

- Nitrogen config types (implementation detail): [NitroUserConfig.ts](https://github.com/mrousavy/nitro/blob/main/packages/nitrogen/src/config/NitroUserConfig.ts)

