# Partner Guide: STX Sponsored Bounty Submission

This guide explains how partner sites can submit bounty entries to our platform on **Stacks (STX)**.

## What this integration does

- Your user remains the on-chain submitter (`tx-sender`).
- Our platform wallet sponsors/pays the STX transaction fee.
- Your backend authenticates with our API using `x-api-key`.

---

## What you need before starting

1. Your partner `x-api-key` from our team
2. A target `bountyId`
3. Your backend service (to call our API securely)
4. A Stacks wallet integration in your frontend (for user signatures)

> Keep `x-api-key` on the server side only. Never expose it in frontend code.

---

## Endpoints

### 1) Create challenge

`POST /api/public/auth/challenge`

Headers:

- `x-api-key: <partner-api-key>`

Body:

```json
{
  "submitterAddress": "ST2..."
}
```

Response:

```json
{
  "data": {
    "nonce": "9f0b...",
    "message": "example.com wants you to sign in with your Stacks account: ...",
    "expiresAt": "2026-05-11T08:00:00.000Z"
  }
}
```

---

### 2) Submit sponsored entry

`POST /api/public/bounties/{id}/submissions`

Headers:

- `x-api-key: <partner-api-key>`
- optional `idempotency-key: <your-unique-request-id>`

Body:

```json
{
  "submitterAddress": "ST2...",
  "originSignedTxHex": "8080...",
  "signedChallenge": "00ab...",
  "challengeNonce": "9f0b...",
  "summary": "Built the requested feature",
  "submissionUrl": "https://example.com/deliverable",
  "externalSubmissionId": "partner-submission-123"
}
```

Response:

```json
{
  "data": {
    "bountyId": "uuid",
    "submissionId": "uuid",
    "txid": "0x...",
    "submitterAddress": "ST2...",
    "xVerified": false
  }
}
```

`xVerified` is `true` only for an X verification bounty whose proof passed. It is `false` for every other bounty type.

---

## Step-by-step partner flow

1. `GET /api/bounties/{id}` and read `submitContractId`, `type`, and `xVerificationMode`.
2. Call `POST /api/public/auth/challenge` with `submitterAddress`.
3. Ask the user to sign the returned `message` in their Stacks wallet.
4. Build a sponsored `submit-entry` call to `submitContractId`, with fee `0` and an empty sponsor slot. The only argument is the bounty id as a string-ascii.
5. Ask the user to origin-sign that transaction. Do not attach your own sponsor signature.
6. Send `originSignedTxHex`, `signedChallenge`, and `challengeNonce` to `POST /api/public/bounties/{id}/submissions`.
7. Receive `submissionId` and `txid`.

A valid partner key can submit to any open Stacks bounty. The key does not have to belong to the bounty creator. Daily limits still apply: 250 sponsored submissions per partner key owner, and 15 per submitter wallet.

---

## Which contract to call

Use `submitContractId` from `GET /api/bounties` or `GET /api/bounties/{id}`. Do not infer the contract from the bounty creation transaction. A custom-split bounty with a bonus NFT is created by `create-bounty-with-nft`, and that transaction is the wrong place to look.

| `type` | Mainnet contract name |
| --- | --- |
| `SingleWinner` | `ZADAO-V2-token-bounties` |
| `MultiWinner`, `XVerification`, `Top3Bidder`, `OnchainVerified` | `ZADAO-V2-MultiW-Bounty` |
| `CustomSplit` | `ZaDAO-Custom-Bounty` |

The contract address is the same for all of them: `SP2GW18TVQR75W1VT53HYGBRGKFRV5BFYNAF5SS5J`. On testnet the names are `single-winner-bounties`, `multi-winner-bounties`, and `custom-split-bounty`. The function is always `submit-entry`.

The transaction must be origin-signed, fee `0`, and the sponsor slot must be unsigned. We sponsor it. A transaction you have already sponsored is rejected.

---

## X verification bounties

`GET /api/bounties/{id}` includes `xVerificationMode` and `socialMediaUrl`.

The submitter wallet must already have connected X on `https://zeroauthoritydao.com`. We verify the reshare or the post with that connection, then sponsor the transaction. A wallet created only for the API has no X connection, and the submission returns 400 with `X account not connected` before any fee is spent.

- `RESHARE`: the user must have reshared `socialMediaUrl`. Send that URL as `submissionUrl`, or omit it and we store the bounty post.
- `SUBMIT_URL`: `submissionUrl` must be a public `x.com` or `twitter.com` status link posted by the connected X account.

A local flag that says verification was skipped does not mark the entry verified. The bounty page lists an X submission only when `xVerified` is true.

---

## Validation and security rules

- `x-api-key` must be a valid partner key. Send it as `x-api-key`, not `Authorization: Bearer`.
- Bounty must be open, not expired, and on Stacks.
- `challengeNonce` is one-time use and expires.
- At least one content field is required: `summary` or `submissionUrl`.
- `submitterAddress` must match the challenge and the origin signature.
- Do not call the website server action. Its action id changes on every deploy.

---

## Error handling

- Challenge expired: request a fresh challenge and re-sign.
- Nonce already used: restart from challenge creation.
- `X account not connected`: the wallet must connect X on this site, then submit again. No transaction was broadcast.
- Contract mismatch: rebuild `submit-entry` against `submitContractId`.
- Sponsor slot already signed: send the origin-signed fee-0 transaction, without your own sponsor.
- Network failure after you received no `txid`: retry with the same `idempotency-key`. If the body says the previous submission is still pending, do not broadcast another `submit-entry`.

---

## Required changes for ONBOARD3

`controllers/bountyController.js` posts through `utils/stacksWallet.js` `submitBountyOnChain` and `submitToZADWebAPI`. That path calls the website server action. Replace it with the public API above.

1. Stop posting to `https://zeroauthoritydao.com/bounty/{id}` with the `Next-Action` header. Delete the hardcoded action id. Call `POST /api/public/auth/challenge` and `POST /api/public/bounties/{id}/submissions` with `x-api-key`.
2. Revoke the API key committed in `bountyController.js` and use the replacement only from the server environment.
3. Read `submitContractId` from `GET /api/bounties/{id}`. Stop resolving the contract from `txId` in `resolveBountyContractName`. That function accepts only `create-bounty`, so a custom-split bounty created with `create-bounty-with-nft` never gets a `submit-entry`.
4. In `submitBountyOnChain`, send the origin-signed fee-0 hex. Remove the `sponsorTransaction` call that attaches the ONBOARD3 fee wallet before the request. We pay the fee. Your current code sends an already sponsored transaction, which this API rejects.
5. Sign the challenge `message` with the submitter wallet and send that signature as `signedChallenge`. The wallet sign-in cookie is not used by this API.
6. For `type === "XVerification"`, connect that same Stacks address to X on this site before submitting. Remove the bypass that logs verification as skipped and still submits. `SUBMIT_URL` needs an `x.com/{user}/status/{id}` link. `RESHARE` is checked against `socialMediaUrl`.
7. Treat HTTP 400 from X verification as a user-facing error. Do not look the transaction up on Hiro and do not retry with a second sponsorship path. No transaction was sent.

---

## Operational notes

- We create a minimal user profile when the submitter wallet is new. X verification still needs that user to connect X on this site.
- Winner payouts use the user wallet, not the sponsor wallet.
- Use a unique `externalSubmissionId` per submission.
