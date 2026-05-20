# 🚀 Open Source Contributions

A documented record of my open source contributions — primarily to **Rocket.Chat**, one of the world's largest open-source communication platforms (monorepo, 1M+ users).

> ** 14 Pull Requests raised · 4 Merged · 2× GSoC Applicant (2025 & 2026)**

---

## 📊 Stats at a Glance

| Metric | Count |
|--------|-------|
| Total PRs Raised | 14 |
| PRs Merged | 4 |
| Repositories Contributed To | 2 (Rocket.Chat, Rocket.Chat.Electron) |
| GSoC Applications | 2 (2025, 2026) |


---


## 🌟 Working Prototype (Highlight)

### feat: Custom Mentions prototype — [`#1`](https://github.com/Naetiksoni08/Rocket.Chat-Open-Source-/pull/1) *(GSoC 2026 proposal - Rocket.Chat Org)*

**This represents the most architecturally complex and significant end-to-end contribution of my open-source journey.**

Built a fully working prototype for a **Custom Mentions** feature — allowing workspace admins to define custom mention triggers (e.g. `@team-frontend`, `@on-call`) that notify specific user groups, similar to `@here` and `@channel` but fully configurable.

**What I built:**
- Admin Management Infrastructure — Developed a fully functional admin dashboard under /admin/custom-mentions supporting full CRUD life-cycle operations.
- Backend REST API endpoints — Designed and implemented secure endpoints (`/v1/custom-mentions.*`) integrated with MongoDB.
- Real-time mention pipeline — when a message contains a custom mention, it triggers notifications to all mapped users.
- Real-time UI Autocomplete Engine —  Built an inline recommendation system in the message composer that dynamically surfaces custom groups and lists active group members as the user types.

**Why it wasn't merged:** Rocket.Chat did not select this project for GSoC 2026, so the upstream PR was never reviewed. The prototype is fully functional and documented in this fork.

---


## ✅ Merged PRs

### 1. fix: Correct sort length access in applyQueryOptions — [`#40190`](https://github.com/RocketChat/Rocket.Chat/pull/40190)
`convertSort()` returns an array, but the code was calling `.length` on it as if it were an object with a built-in prototype method. This meant the sort length always returned `1`, silently breaking multi-field sorts (e.g. `{ lm: -1, name: 1 }`). Fixed by iterating the array correctly so all sort fields are respected.

---

### 2. fix: use i18n key for RoleForm description hint text — [`#40177`](https://github.com/RocketChat/Rocket.Chat/pull/40177)
The hint text in the RoleForm (Admin → Permissions → New Role) was hardcoded as a plain English string, bypassing Rocket.Chat's translation system. Users with non-English language preferences saw an untranslated string. Replaced it with the correct i18n key so it renders properly across all supported languages (pt-BR, de, es, ko, zh, ja, and more).

---

### 3. fix(ux): prevent modal from closing when team/channel creation fails — [`#38611`](https://github.com/RocketChat/Rocket.Chat/pull/38611)
When team or channel creation failed due to an API error, the `onClose()` callback inside a `finally` block was executing regardless — closing the modal and losing the user's input. Fixed by moving `onClose` out of `finally` so the modal stays open on error, preserving form data and allowing the user to retry without re-entering everything.

---

### 4. Fix: Prevent text selection in WindowDragBar — [`#3001`](https://github.com/RocketChat/Rocket.Chat.Electron/pull/3001)
In the Electron desktop app, dragging the custom title bar caused unintentional text selection, creating a jarring visual experience. Added `user-select: none` to the `WindowDragBar` styles, eliminating accidental highlighting and making the drag interaction feel smooth and intentional.

---


## 🔄 Open PRs (Under Review)

### 1. fix: pass error message string instead of Error object to toast dispatcher — [`#40244`](https://github.com/RocketChat/Rocket.Chat/pull/40244)
When certain chat actions (ReadOnly, Join, Pass, etc.) failed, a full `Error` object was passed to the toast dispatcher instead of `error.message`. This caused the toast to display `[object Object]` instead of a human-readable message. Extracted the string properly so users see the actual failure reason.

---

### 2. fix: remove erroneous 'service' string literal from isAvatarUrl type guard — [`#40243`](https://github.com/RocketChat/Rocket.Chat/pull/40243)
The `isAvatarUrl` type guard included `'service'` as a valid URL object key — but `'service'` is not a recognized property of any avatar URL object in the codebase. This caused the guard to return `true` for objects that aren't valid avatar URLs, leading to incorrect downstream logic. Removed the erroneous literal to make the guard accurate.

---

### 3. fix: use emoji `_id` instead of filter key for collection data lookup — [`#40221`](https://github.com/RocketChat/Rocket.Chat/pull/40221)
The emoji picker was using a generic filter key to look up emoji data from the collection, but the correct identifier is `_id`. This caused lookup failures where emojis would return `undefined` despite existing in the collection. Switched the lookup to use `_id` directly, fixing emoji retrieval across the picker.

---

### 4. fix: call abort() in useEffect cleanup to cancel WebDAV request on unmount — [`#40220`](https://github.com/RocketChat/Rocket.Chat/pull/40220)
When a component using WebDAV file uploads was unmounted mid-upload (e.g. closing a dialog), the in-progress `XMLHttpRequest` was never cancelled. This left dangling network requests, potential memory leaks, and continued background activity invisible to the user. Added `abort()` in the `useEffect` cleanup to cancel in-flight requests on unmount.

---

### 5. fix: save recent emojis when selected from composer popup and fix emoji sort — [`#40167`](https://github.com/RocketChat/Rocket.Chat/pull/40167)
Two related emoji bugs: (1) Emojis selected via the composer popup weren't being saved to the "recent" list, so the recents section stayed empty. (2) The emoji sort logic was using a generic filter key instead of `_id` for collection lookups, causing ordering to break. Fixed both — recents now persist correctly and sort order is restored.

---

### 6. fix: add missing permission check to feature-preview admin sidebar item — [`#38934`](https://github.com/RocketChat/Rocket.Chat/pull/38934)
The "Feature Preview" item in the admin sidebar was visible to users who didn't have the required admin permissions. Added the missing permission guard so the item only renders for authorized users, preventing unauthorized access to the feature-preview settings panel.

---
 
### 7. fix: ensure toast notifications appear above modals — [`#38870`](https://github.com/RocketChat/Rocket.Chat/pull/38870)
Toast notifications were being rendered behind open modals due to a z-index conflict — making critical feedback (errors, confirmations) invisible to users mid-flow. Fixed by adjusting the z-index in `main.css` to ensure toasts always render on top of modal overlays.


---


## 🚫 Closed Prs


### 1. fix(omnichannel): prevent duplicate agent addition with client-side validation — [`#38702`](https://github.com/RocketChat/Rocket.Chat/pull/38702)
In the Omnichannel department settings, clicking "Add Agent" without changing selection allowed the same agent to be added multiple times. The root cause was a strict equality check (`===`) that compared display names (e.g. "Rocket.Cat") but the underlying lookup used `.toLowerCase()`, causing a mismatch. Added client-side duplicate validation to block re-addition before the API call.

---

All contributions are made directly to the upstream repositories. PR links above take you directly to the GitHub discussion, code review, and maintainer feedback for each.

---

## 🛠️ Tech Involved

`TypeScript` · `React` · `Meteor.js` · `MongoDB` · `WebSockets` · `REST APIs` · `Electron` · `i18n` · `Monorepo architecture`
