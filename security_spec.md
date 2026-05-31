# Security Spec - DilKiDidi

## 1. Data Invariants
- **Public Gossip Safety**: Confessions and comments can be created anonymized by anyone, but they cannot be edited or deleted once created, preventing malicious scrubbing.
- **Strict Identity Alignment**: User Profiles under `/users/{userId}` can only be read, modified, or set by the authentic owner where `request.auth.uid == userId`.
- **Anatomy of reactions**: When reacting to a confession, only the sub-keys of the `reactions` map may increment; the content text, timestamp, and metadata must remain completely unmodified (immortal fields).
- **ID String Sanitization**: Document IDs must match standard path patterns: Alphanumeric characters with size strictly bounded (<= 128 chars).

## 2. The "Dirty Dozen" Payloads (Exploit Scenarios)
1. **Malicious Profile Read (PII Lock)**: Attacker attempts to read `/users/bestie-1234` while logged in as `user-hack-99`. (Expected outcome: `PERMISSION_DENIED`)
2. **Ghost Profile Registration**: Registering a profile with an arbitrary custom UID that doesn't match the current authenticated user's `auth.uid`. (Expected outcome: `PERMISSION_DENIED`)
3. **Ghost Profile Hack (Write Spoofing)**: Attacker attempts to set the `isPremium` field to true directly via client-side SDK. (Expected outcome: `PERMISSION_DENIED`)
4. **ID Poisoning Attack (Denial of Wallet)**: Inject a 10KB junk-character string as a document ID for a confession or post. (Expected outcome: `PERMISSION_DENIED`)
5. **Gossip Text Hijacking (Update Overwrite)**: User `A` tries to overwrite User `B`'s confession text with custom content or slurs. (Expected outcome: `PERMISSION_DENIED`)
6. **Confession Creation with Missing Keys**: Attempt to add a confession post missing the `reactions` map or required size stamps. (Expected outcome: `PERMISSION_DENIED`)
7. **Negative Reaction Tallies**: Send an update to set the `laugh` reaction counter to `-15`. (Expected outcome: `PERMISSION_DENIED`)
8. **Malicious Comments Injection**: Nesting unauthorized fields (e.g. `isDidiAdmin: true`) inside a simple comment map. (Expected outcome: `PERMISSION_DENIED`)
9. **Creation of Orphan Comments**: Creating a comment under an invalid parent document ID consisting of non-sanitized characters. (Expected outcome: `PERMISSION_DENIED`)
10. **State Corruption (Immortality Check)**: Modifying the `createdAt` or ID parameters during a reaction event update. (Expected outcome: `PERMISSION_DENIED`)
11. **Gems Inflation Exploitation**: Injecting a custom update operation to pump user profile gem values without doing daily challenges. (Expected outcome: `PERMISSION_DENIED`)
12. **Blanket Collection Scanning**: Unauthenticated users attempting to list and download the entirety of users profile database. (Expected outcome: `PERMISSION_DENIED`)

## 3. Test Suite (firestore.rules.test.ts stub)
```typescript
import { assertFails, assertSucceeds, initializeTestEnvironment } from '@firebase/rules-unit-testing';

// Verification unit test blueprint tracking the 12 scenarios
describe('Zero-Trust Security Rules Validation', () => {
  it('Should reject unauthorized profile reads (Scenario 1)', async () => {
    // Test logic asserting failure
  });
  it('Should block spoofed profiles creation (Scenario 2)', async () => {
    // Assert logic blocking non-matching UID paths
  });
  it('Should block malicious text updates (Scenario 5 & 10)', async () => {
    // Assert immutable field logic
  });
});
```
