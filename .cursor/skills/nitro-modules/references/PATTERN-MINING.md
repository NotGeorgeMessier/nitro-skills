# Patterns — awesome list + reference pick

**When:** best practices, layout, code samples from real Nitro modules.

**List (raw):** [awesome-nitro-modules.md](https://raw.githubusercontent.com/mrousavy/nitro/main/docs/docs/resources/awesome-nitro-modules.md)

## Classify module (aggregate)

1. Open `nitro.json` → `autolinking`.
2. Per hybrid key: collect all `"language"` under `all` / `ios` / `android`.
3. `hasCpp` = any `c++` or `cpp` (treat as C++).
4. `hasSwiftKotlin` = any `swift` or `kotlin`.
5. Label: both → **mixed**; only C++ → **cpp**; else → **swift/kotlin**.

Pick example with **same** label, or **mixed** if either side fits.

## Rank reference package (best first; skip step if no data)

1. **mrousavy** — repo `github.com/mrousavy/`* or npm owner clearly that account. Strongest.
2. **Nitro contributors** — maintainer on [nitro contributors](https://github.com/mrousavy/nitro/graphs/contributors) or recent [mrousavy/nitro](https://github.com/mrousavy/nitro) commits. Trust signal.

**Fallback:** any awesome-list row OK—list curated.

**Local starter samples:** [react-native-nitro-test](https://github.com/mrousavy/nitro/tree/main/packages/react-native-nitro-test) and [react-native-nitro-test-external](https://github.com/mrousavy/nitro/tree/main/packages/react-native-nitro-test-external) are simple in-repo packages. They are useful for first steps, trivial examples, and minimal code samples.

## Workflow

1. Classify target module (rule above).
2. Read awesome list → shortlist matching type (or mixed).
3. Apply rank → pick 1 (or few) reference repos.
4. Read their `nitro.json`, then `cpp/`, `android/`, `ios/` as needed.
5. Propose diffs; link **exact file/commit** used.
6. Bad fit → try next list entry.

