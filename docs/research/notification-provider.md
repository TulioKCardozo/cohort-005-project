# Which notification provider should Cadence use?

Research for [issue #4](https://github.com/TulioKCardozo/cohort-005-project/issues/4) (map: #3). Checked 2026-12-12 against vendor pricing pages, vendor docs and the npm registry (`npm view <pkg> version peerDependencies`). Cadence runs React 19.2 and React Router 8.3. It needs only the in-app channel, at dev grade.

## Recommendation: Knock

Knock fits every criterion, and its free plan has no workflow cap. Novu is the runner-up and comes close.

1. **Free tier fits.** The free plan allows 10,000 messages a month, unlimited workflows, unlimited environments, unlimited stored users and unlimited feed retention. It does not hard-cap: going over the limit leads to a billing conversation the next month. Novu's free plan allows only **5 workflows**. If each Cadence notification type is a workflow, as both providers model them, a notification list that covers four roles will probably go past 5.
2. **Dev-friendly auth.** Enhanced security mode (a signed user token) is off by default and can stay off in the development environment. Locally the feed needs only the public key and a user id, which works well with the DevUI user switcher.
3. **React 19 support.** `@knocklabs/react` 0.15.1 declares `react ^17 || ^18 || ^19`. Its `next` and `@tanstack/react-router` peer dependencies are optional. It ships a real-time prebuilt feed and headless hooks.
4. **Reseed story.** Recipients are string ids, and they can be identified inline in the trigger call. Users can be deleted through the API (`DELETE /v1/users/{user_id}`, "Permanently delete a user and all associated data").
5. **Templates.** Templates live in the dashboard by default. The Knock CLI can pull and push workflows and templates to a local directory, so they can be version-controlled later.

The main cost is Tailwind styling of the **prebuilt** feed. That feed is styled with `--rnf-*` CSS variables and `rnf-` classes, not Tailwind classes. For an all-Tailwind inbox, use the headless hooks, or a custom `renderItem` inside the prebuilt popover. Novu's prebuilt Inbox handles Tailwind better, because it accepts Tailwind classes in `appearance.elements`. Choose Novu if the notification list turns out to need 5 or fewer workflows.

## Comparison

| | **Knock** | **Novu** | **MagicBell** | **Courier** | **SuprSend** |
|---|---|---|---|---|---|
| 1. Free tier | 10k messages/mo; unlimited workflows, envs, users; unlimited feed retention; Knock branding on feed [1] | 10k workflow runs/mo; unlimited subscribers; **5 workflows**, 2 envs; inbox retention 30 days; branding [2] | "Builder" $0: **1,000 deliveries/mo**; unlimited users; pricing page doesn't confirm Inbox is included [3] | 10k sends/mo; pricing page doesn't confirm Inbox is on the free plan [4] | 10k notifications/mo; in-app feed included with SuprSend branding [5] |
| 2. Node trigger / TS SDK | `@knocklabs/node` 1.43.0 (TS) | `@novu/api` 3.21.0 (TS) | `magicbell-js` / REST | `@trycourier/courier` 10.6.1 (TS) | `@suprsend/node-sdk` 1.15.1 |
| 3. React 19 feed | `@knocklabs/react` 0.15.1, peer `react ^17\|\|^18\|\|^19`. Prebuilt (`NotificationIconButton`, `NotificationFeedPopover`) **and** headless (`useNotifications`, `useNotificationStore`) [6][7] | `@novu/react` 3.21.1, peer `react ^18\|\|^19`. Prebuilt `<Inbox>` **and** headless (`useNotifications`, `useCounts`, `useNovu`) [8][9] | `@magicbell/react` 1.14.0 (no React peer declared); legacy `@magicbell/magicbell-react` 11.5.1 peer `react >=18.3.1` | `@trycourier/courier-react` 9.3.7, peer `react >=18` (v9 supports React 18+) [10] | `@suprsend/react` 1.6.0, peer `react >=16.8`; drop-in and headless; `@suprsend/react-inbox` is end-of-support [11] |
| Tailwind styling | Prebuilt: `--rnf-*` CSS vars / replace CSS / `renderItem`. Headless: full Tailwind [7] | Prebuilt accepts Tailwind classes via `appearance.elements` [8]; headless: full Tailwind | not verified | not verified | not verified |
| 4. Identity | Your own string `id` (≤256 chars, no `/` or `#`, immutable); identify inline in the trigger by passing a recipient object [12][13] | Your own string `subscriberId`; created just-in-time on trigger [14] | `external_id` or email; upsert [15] | `user_id` string | `distinct_id` string |
| Browser token | Optional: "enhanced security mode" RS256 JWT; off by default, can stay off in dev [16] | Optional: HMAC-SHA256 `subscriberHash` toggle in In-App provider settings [17] | User JWT signed HS256 with project secret [18] | **Required**: JWT from `POST /auth/issue-token` [19] | Optional: "enhanced security mode" ES256 JWT [20] |
| 5. Live updates | Yes, websocket real-time feed [7] | Yes, websocket; hooks auto-update [9] | Yes (`reconnecting-websocket` dependency) | Yes, "sync in real time" [10] | not verified |
| 6. Delete via API | `DELETE /v1/users/{user_id}`, "all associated data" [21] | `DELETE /v2/subscribers/{id}`, deletes "associated messages, preferences, and topic subscriptions" [22] | not found in docs | `DELETE /profiles/{user_id}` (profile and contact details only) [23] | `DELETE /v1/user/{distinct_id}/` [24] |
| 7. Templates | Dashboard (Liquid); CLI pull/push to local files [25] | Dashboard editor, or code-first via Novu Framework, which needs a Bridge endpoint over a tunnel [26] | Dashboard / API payload | Dashboard | Dashboard |

Other providers considered: none were strong enough to add. The five above are the established hosted in-app feed providers that have React SDKs.

### Why not the others

- **Courier:** every browser session needs a server-minted JWT, and the pricing page doesn't confirm the Inbox is on the free plan.
- **MagicBell:** the free tier is 1,000 deliveries a month, a user JWT is needed, and the docs show no user-delete endpoint.
- **SuprSend:** viable (10k/mo, optional token), but its docs are thinner and its React SDK was recently replaced (`react-inbox` → `react`).
- **Novu:** the 5-workflow cap on the free plan is the only real blocker.

## Facts later tickets depend on (Knock)

- **Identity mapping:** Knock user ids are strings you choose. Stringify Cadence's numeric user id, and add a prefix if you like (Knock suggests prefixes such as `customer_123`). Ids cannot change after they are set and may not contain `/` or `#` [12].
- **Creating users:** pass a full recipient object (`{ id, name, email }`) in the trigger. Knock then guarantees the recipient is identified before the workflow runs, so no separate sync step is needed. A bare string id refers to "a user that you have previously identified" [13].
- **Reseed / reused ids:** call `users.delete` (`DELETE /v1/users/{user_id}`) per seeded user during reseed. It "permanently delete[s] a user and all associated data" [21]. Where a deleted user was the *actor* of in-app messages, those messages show a "missing user" marker [12]. The docs do not say outright that the deleted recipient's feed items are purged, so test this. The fallback is to namespace ids per seed run.
- **Browser auth:** with enhanced security off (the default, and fine for the dev environment), `KnockProvider` needs only the public API key and the user id. Switching users in DevUI means re-rendering the provider with a new `userId`. In production you would enable it and mint an RS256 JWT server-side with the signing key [16].
- **React support:** both prebuilt and headless components exist. Headless hooks don't mark items as seen automatically, so call `feedClient.markAsSeen` / `markAllAsSeen` yourself [6]. The prebuilt feed is real-time over websockets [7].
- **Templates:** they live in the Knock dashboard, in workflows per channel step and written in Liquid. The Knock CLI can pull and push them to a `knockDir` in the repo [25].
- **Secrets:** a secret API key for the server (Node SDK) and a public key plus the feed channel id for the browser. All of them go in `.env`.

## Sources

1. Knock pricing: https://knock.app/pricing
2. Novu pricing: https://novu.co/pricing
3. MagicBell pricing: https://www.magicbell.com/pricing
4. Courier pricing: https://www.courier.com/pricing
5. SuprSend pricing: https://www.suprsend.com/pricing
6. Knock headless feed: https://docs.knock.app/in-app-ui/react/headless/feed
7. Knock React feed: https://docs.knock.app/in-app-ui/react/feed
8. Novu Inbox styling: https://docs.novu.co/platform/inbox/react/styling
9. Novu headless mode: https://docs.novu.co/platform/inbox/headless-mode
10. Courier Inbox overview: https://www.courier.com/docs/platform/inbox/inbox-overview
11. SuprSend React inbox: https://docs.suprsend.com/docs/inbox-react
12. Knock users: https://docs.knock.app/concepts/users
13. Knock trigger API: https://docs.knock.app/send-notifications/triggering-workflows/api
14. Novu subscribers: https://docs.novu.co/platform/concepts/subscribers
15. MagicBell user: https://www.magicbell.com/docs/primitive/user
16. Knock security: https://docs.knock.app/in-app-ui/security-and-authentication
17. Novu production / HMAC: https://docs.novu.co/platform/inbox/prepare-for-production
18. MagicBell user JWT: https://www.magicbell.com/docs/api/authentication/user
19. Courier Inbox auth: https://www.courier.com/docs/platform/inbox/authentication
20. SuprSend client auth: https://docs.suprsend.com/docs/client-authentication
21. Knock delete user: https://docs.knock.app/api-reference/users/delete
22. Novu delete subscriber: https://docs.novu.co/api-reference/subscribers/delete-a-subscriber
23. Courier delete profile: https://www.courier.com/docs/api-reference/user-profiles/delete-a-profile
24. SuprSend delete user: https://docs.suprsend.com/reference/delete-user
25. Knock CLI: https://docs.knock.app/developer-tools/knock-cli
26. Novu Framework: https://docs.novu.co/framework/overview
27. npm registry, `npm view` on 2026-12-12: versions and peer dependencies in the table
