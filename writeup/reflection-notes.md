# Reflection Notes

The person submitting this campaign should write the final reflection personally. These notes summarize what happened during this fresh run and can be used as memory joggers.

## Things Learned During The Process

- CKB stores value in cells, and a lock script defines the condition required to spend those cells.
- The same `hash-lock.bc` contract appears in the deployment artifacts and then becomes a cell dependency used by the frontend transaction.
- The frontend generated a lock address from the deployed script info and the hash of the chosen preimage.
- Unlocking the cell required putting the matching preimage into the transaction witness.
- The balance changed from `450 CKB` after deposit to `326.99999 CKB` after unlocking and transferring `123 CKB`.

## Setup Or Debugging Notes

- OffCKB was already installed and running locally.
- The fresh frontend was run on `localhost:3003` because other local projects were already using ports `3000`, `3001`, and `3002`.
- The project needed Windows-compatible command paths for local binaries during build and deploy.
- pnpm dependency build approvals were required before the contract build worked cleanly.

## Weaknesses Of The `hash_lock` Example

- The preimage is revealed in the transaction witness when the lock is unlocked.
- Once the preimage is public, any other cells using the same hash become risky.
- Partial withdrawals can leave remaining funds protected by a secret that has already been revealed.
- The simple hash lock only proves knowledge of the preimage; it does not prove ownership through a private key signature.

## Possible Improvements To Mention

- Avoid reusing the same secret/hash.
- Spend all cells protected by a revealed preimage.
- Combine the hash condition with signature authorization.
- Use a production-ready lock design such as Omnilock for real funds.
- Add stricter transaction rules so the script does not rely only on secret knowledge.

## Draft Structure For The Submitter

1. One paragraph about what CKB concept became clearer.
2. One paragraph about a setup/debugging issue and how it was solved.
3. One paragraph about why witness data matters.
4. One paragraph about the weakness of the hash-lock pattern.
5. One paragraph about how the pattern could be improved.
