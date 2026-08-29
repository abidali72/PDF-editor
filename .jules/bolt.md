## 2026-08-29 - React Editor & Word Count Memoization
**Learning:** Computing word counts via HTML string regex replace/split on every parent state update (e.g. status polling or message updates) unnecessarily burns main thread CPU. Wrapping editor subcomponents in `React.memo` and expensive string operations in `useMemo` prevents unnecessary re-renders.
**Action:** Always memoize derived text stats and rich text editor component wrappers when parent state frequently updates during async status polling.
