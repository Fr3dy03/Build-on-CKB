# Submission Details

## Campaign Requirement

Share proofs of tutorial completion for the OffCKB **Build a Simple Lock** tutorial, including setup, deployment, frontend use, deposit, and unlock/transfer proof.

## Repository

```text
https://github.com/Fr3dy03/Build-on-CKB
```

## Proof Index

```text
https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/README.md
```

## Reflection

```text
https://github.com/Fr3dy03/Build-on-CKB/blob/main/writeup/reflection.md
```

## Completed Steps

- Set up and verified OffCKB locally.
- Ran local CKB devnet.
- Built the `hash-lock.bc` custom lock script.
- Deployed the custom lock script to OffCKB devnet.
- Synced deployment artifacts into the frontend dApp.
- Ran the dApp frontend on `localhost:3003`.
- Generated a hash-lock address from a custom preimage.
- Deposited `450 CKB` into the hash-lock address.
- Used the frontend dApp to unlock and transfer `123 CKB`.
- Verified the final hash-lock balance decreased after the frontend unlock.

## Direct Proof Files

Terminal proofs:

```text
evidence/terminal/01-setup-and-devnet.png
evidence/terminal/02-contract-build-success.png
evidence/terminal/03-lock-script-deployed.png
evidence/terminal/04-frontend-running.png
evidence/terminal/05-deposit-proof.png
evidence/terminal/06-frontend-unlock-proof.png
```

dApp proofs:

```text
evidence/dapp/04-frontend-generated-lock-address.png
evidence/dapp/05-deposit-balance-450ckb.png
evidence/dapp/06-frontend-unlock-123ckb-success.png
evidence/dapp/07-final-balance-after-unlock.png
```

## Transaction Details

Lock script deployment:

```text
0xab1c4932b1351d9437b0b62f6ae43e1eb2569dbeda89b241c1f7c55dd7d7c3a5
```

Hash-lock address:

```text
ckt1qzkymvxscq5t5rtnmmy7uhn28sxf3lxle2y4gq4r9pwksr5kfh95vqgqqrxjvt9nnk0g8a372s26263rnqhmdtnehxf78nehrsf044ca6g63jpy94wcfy5etapxk5kh638w9um7e7xm7ftjfgwuhqmwpjjnm73qpzs4pru30
```

Deposit transaction:

```text
0x40d06798125fd1de08c9c0982cf4ebea2272271200048a83630d3ce79609e299
```

Frontend unlock transaction:

```text
0xae34675c1dda3a684a12efaef473862419c347988546c27e7f843436c3220d23
```

## Frontend Unlock Details

```text
Preimage: Nervos proof run two
Transfer amount: 123 CKB
Initial hash-lock balance after deposit: 450 CKB
Final hash-lock balance after unlock: 326.99999 CKB
```

## Suggested Campaign Response

```text
Here is my submission for the OffCKB Build a Simple Lock campaign:

https://github.com/Fr3dy03/Build-on-CKB

Proof index:
https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/README.md

Reflection:
https://github.com/Fr3dy03/Build-on-CKB/blob/main/writeup/reflection.md

I completed the tutorial by setting up OffCKB, building and deploying the custom hash-lock script, running the frontend dApp, depositing CKB into the generated hash-lock address, and unlocking/transferring CKB through the frontend.

Deployment tx:
0xab1c4932b1351d9437b0b62f6ae43e1eb2569dbeda89b241c1f7c55dd7d7c3a5

Deposit tx:
0x40d06798125fd1de08c9c0982cf4ebea2272271200048a83630d3ce79609e299

Frontend unlock tx:
0xae34675c1dda3a684a12efaef473862419c347988546c27e7f843436c3220d23
```
