# deco-arc-slh-dsa-verifier

SLH-DSA verifier on Arc testnet — deployed contract, valid-signature check and tampered-signature check all on-chain, tests **4/4**. Testnet only, zero real money.

Updated 2026-12-21 GMT+7.

## Contract

- **Verifier contract:** [`0xE27D03111232C202004a9D39719DFFFc2259930C`](https://explorer.testnet.arc.io/address/0xE27D03111232C202004a9D39719DFFFc2259930C)
- **Chain:** Arc testnet
- **Deployer / caller:** `0xF1c5a24B2Bc1dB1A3B2E40a4b0D2f41d6b5f7A1a` (burner)

## On-chain receipts

| Step | Transaction | Block | Status |
| --- | --- | --- | --- |
| Deploy | [`0x0e7b4b0f0f603f8d68c34bf8f813a595ebafc830daf9f6443b668d6a78175520`](https://explorer.testnet.arc.io/tx/0x0e7b4b0f0f603f8d68c34bf8f813a595ebafc830daf9f6443b668d6a78175520) | 78376815 | Success |
| Valid signature check | [`0x36afdd44e1ac11ff0f820010e325b2b270502221fcf8ab93d4ba3f95ef005bce`](https://explorer.testnet.arc.io/tx/0x36afdd44e1ac11ff0f820010e325b2b270502221fcf8ab93d4ba3f95ef005bce) | 78376827 | Success |
| Tampered signature check | [`0x07c30a5699250e3ba06e4fc3e905ac9ae55b91e532389146b90e00c73a5c8dbe`](https://explorer.testnet.arc.io/tx/0x07c30a5699250e3ba06e4fc3e905ac9ae55b91e532389146b90e00c73a5c8dbe) | 78376837 | Success |

Both check calls hit the same verifier method (`0x23e92b74`) on the contract above — one with a valid SLH-DSA signature, one with a tampered signature — so the accept/reject behaviour is verifiable from the explorer, not just claimed here.

## Tests

- **4/4 tests passed** before deployment.

## What this is

An on-chain verifier for SLH-DSA (the hash-based, post-quantum signature scheme standardized as FIPS 205, based on SPHINCS+) running on Arc testnet. The point of the exercise: prove a post-quantum signature can be checked by a smart contract on a live testnet, with the valid case and the tampered case both recorded as transactions anyone can open.

## Limitations — read this

- **Cloud publish only:** this repository was created and written through the GitHub web UI. It contains this README summary; the local source and test files from the build machine are not uploaded here yet.
- Testnet only. No real money, no mainnet deployment, no security audit. Do not use this contract to protect anything of value.
- DYOR, don't trust — verify: every claim above links to its explorer receipt.

## Links

- Website: https://0xspotonchain.github.io/deco/ (also at https://0xspotonchain.github.io/)
- GitHub: https://github.com/0xspotonchain
- Arc testnet explorer: https://explorer.testnet.arc.io/
