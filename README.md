# CKB Hash Lock Devnet Lab

This repository contains a fresh OffCKB **Build a Simple Lock** campaign run.

It includes:

- A runnable Simple Lock tutorial project in `application/`
- Fresh deployment, deposit, and frontend unlock transaction evidence
- Clean terminal-style proof screenshots generated from the actual command outputs
- dApp screenshots showing the hash-lock address, deposited balance, frontend unlock tx hash, and final balance
- Submission details and reflection notes in `writeup/`

Repository: https://github.com/Fr3dy03/Build-on-CKB

## Fresh Run Summary

| Item | Value |
|---|---|
| Network | OffCKB devnet |
| Frontend URL used | `http://localhost:3003` |
| Lock script | `hash-lock.bc` |
| Code hash | `0xcd262cb39d9e83f63e5415a56a23982fb6ae79b993e3cf371c12fad71dd23519` |
| Deployment tx | `0xab1c4932b1351d9437b0b62f6ae43e1eb2569dbeda89b241c1f7c55dd7d7c3a5` |
| Preimage used | `Nervos proof run two` |
| Hash-lock address | `ckt1qzkymvxscq5t5rtnmmy7uhn28sxf3lxle2y4gq4r9pwksr5kfh95vqgqqrxjvt9nnk0g8a372s26263rnqhmdtnehxf78nehrsf044ca6g63jpy94wcfy5etapxk5kh638w9um7e7xm7ftjfgwuhqmwpjjnm73qpzs4pru30` |
| Deposit tx | `0x40d06798125fd1de08c9c0982cf4ebea2272271200048a83630d3ce79609e299` |
| Deposit amount | `450 CKB` |
| Frontend unlock tx | `0xae34675c1dda3a684a12efaef473862419c347988546c27e7f843436c3220d23` |
| Frontend unlock amount | `123 CKB` |
| Final hash-lock balance | `326.99999 CKB` |

## Repository Layout

```text
.
|-- application/           # Runnable Simple Lock project
|-- evidence/
|   |-- terminal/          # Clean terminal proof screenshots and text
|   |-- dapp/              # dApp screenshots
|   |-- transactions/      # Extracted tx/address/page evidence
|   `-- artifacts/         # Deployment/build artifacts
`-- writeup/               # Submission details and reflection notes
```

## Direct Proof Links

### Terminal Proofs

- [Setup and OffCKB devnet](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/terminal/01-setup-and-devnet.png)
- [Contract build success](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/terminal/02-contract-build-success.png)
- [Lock script deployed](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/terminal/03-lock-script-deployed.png)
- [Frontend running](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/terminal/04-frontend-running.png)
- [Deposit proof](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/terminal/05-deposit-proof.png)
- [Frontend unlock proof](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/terminal/06-frontend-unlock-proof.png)

### dApp Proofs

- [Generated hash-lock address](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/dapp/04-frontend-generated-lock-address.png)
- [Deposit balance in dApp](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/dapp/05-deposit-balance-450ckb.png)
- [Frontend unlock tx hash in dApp](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/dapp/06-frontend-unlock-123ckb-success.png)
- [Final balance after unlock](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/dapp/07-final-balance-after-unlock.png)

### Transaction and Artifact Proofs

- [Lock address metadata](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/transactions/lock-address.json)
- [Frontend unlock tx details](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/transactions/frontend-unlock-txhash.txt)
- [Deployment artifact scripts.json](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/artifacts/scripts.json)
- [System scripts.json](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/artifacts/system-scripts.json)
- [Built hash-lock bytecode](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/artifacts/hash-lock.bc)
- [Built hash-lock JS bundle](https://github.com/Fr3dy03/Build-on-CKB/blob/main/evidence/artifacts/hash-lock.js)
- [Submission details](https://github.com/Fr3dy03/Build-on-CKB/blob/main/writeup/submission-details.md)
- [Reflection notes](https://github.com/Fr3dy03/Build-on-CKB/blob/main/writeup/reflection-notes.md)

## Reproduce The Run

Install tools:

```powershell
npm install -g @offckb/cli pnpm
```

Start OffCKB devnet:

```powershell
offckb node
```

Build and deploy:

```powershell
cd application
pnpm install
pnpm build
offckb deploy --network devnet --target dist --output deployment -y
```

Run the frontend:

```powershell
Copy-Item .\deployment\scripts.json .\frontend\deployment\scripts.json -Force
Copy-Item .\deployment\system-scripts.json .\frontend\deployment\system-scripts.json -Force
cd .\frontend
Copy-Item .\.env.example .\.env -Force
pnpm run dev -p 3003
```

Open:

```text
http://localhost:3003
```
