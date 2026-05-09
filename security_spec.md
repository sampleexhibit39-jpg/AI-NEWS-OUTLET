# Security Specification for The AI Agent Daily

## Data Invariants
1. A `Subscriber` must have a valid email and matching `subscribedAt` timestamp.
2. A `NewsItem` must have a title, summary, and source URL.
3. Access to write `news` items or `settings` is restricted to authenticated administrators.
4. Anyone (even unauthenticated) can create a `Subscriber` entry (to allow signups), but they cannot read the list.

## The Dirty Dozen Payloads

### 1. Identity Spoofing (Subscriber)
- Payload: `{ "email": "victim@example.com", "subscribedAt": "2020-01-01T00:00:00Z" }`
- Attempt: Create a subscriber with a fake timestamp.
- Expected: REJECT (must use server time).

### 2. Privilege Escalation (Settings)
- Payload: `{ "niche": "Hacking", "lastSyncAt": "..." }`
- Attempt: Unauthorized user updates the niche.
- Expected: REJECT (not an admin).

### 3. Resource Poisoning (News ID)
- Attempt: Create a news item with a 1MB string ID.
- Expected: REJECT (ID size check).

### 4. Malicious News Content
- Payload: `{ "title": "A".repeat(10000), "summary": "...", "sourceUrl": "...", "publishedAt": "..." }`
- Attempt: Create a news item with a massive title.
- Expected: REJECT (String size validation).

### 5. Orphaned Subscriber
- Payload: `{ "email": "not-an-email" }`
- Attempt: Create subscriber with invalid email format.
- Expected: REJECT (Email regex check).

### 6. PII Leak (Subscriber List)
- Attempt: Anonymous user lists the `/subscribers` collection.
- Expected: REJECT (Sensitive data isolation).

### 7. State Shortcutting (News Sync)
- Attempt: Update `lastSyncAt` without being an admin.
- Expected: REJECT.

### 8. Shadow Field Injection (News)
- Payload: `{ "title": "...", "summary": "...", "sourceUrl": "...", "publishedAt": "...", "isAdmin": true }`
- Attempt: Inject a `isAdmin` field into a news document.
- Expected: REJECT (Strict keys validation).

### 9. Delete-All (News)
- Attempt: Non-admin deletes all news items.
- Expected: REJECT.

### 10. Update-Gap (News)
- Payload: `{ "title": "Updated" }`
- Attempt: Update only the title of a news item.
- Expected: REJECT (Must use server timestamp for `updatedAt` if applicable, or only specific fields allowed).

### 11. Fake Source URL
- Payload: `{ "sourceUrl": "javascript:alert(1)" }`
- Attempt: Inject XSS via source URL.
- Expected: REJECT (URL format/prefix validation).

### 12. Denial of Wallet (Settings)
- Attempt: Rapidly update settings 1000 times.
- Expected: REJECT (Auth checks first).
