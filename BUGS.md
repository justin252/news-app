# Bugs

| # | Location | Bug | Severity | Status |
|---|----------|-----|----------|--------|
| 1 | `frontend/src/index.tsx:7-8` | Imports `firebase-admin` + `express` in client — crash | High | Open |
| 2 | `backend/index.ts:91` | `compare()` uses `indA` for both articles | Medium | Open |
| 3 | `frontend/src/App.tsx:118` | `onChange={() => fetchUserPrefs}` returns ref, never calls | Medium | Open |
| 4 | `frontend/src/Following.tsx:93` | `filteredArticles===[]` reference equality, always false | Medium | Open |
| 5 | `backend/index.ts:248` | `onSnapshot` in GET handler leaks listener | High | Open |
| 6 | `frontend/src/App.tsx:93` | `setFollowing(d.categories)` type mismatch | Medium | Open |
| 7 | `backend/index.ts:6` | Unused `firebase/app` import in server | Low | Open |
| 8 | `frontend/src/Authenticated.tsx:16-23` | Firebase client config hardcoded (public, low risk) | Low | Open |
