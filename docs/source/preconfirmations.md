# ⚡ Preconfirmations

BAM Preconfirmations are a stream of the transactions a BAM Node has
**dispatched to the current leader** to execute, published before those transactions are shredded and
propagated across the network. Subscribers see what the slot is building on further
upstream than any shred-based feed. Early testing with distribution partners measured a
**p50 advantage of 5–10 ms** over their existing shred streams.

**Full documentation:** [bam.dev — Preconfirmations](https://bam.dev/docs/bam/preconfirmations/)

## What a preconfirmation is, and is not

- **Scheduled work, not a guess.** A transaction appears only after BAM has scheduled it
  and dispatched it to the leader.
- **Not a commitment from the leader.** Dispatched work can still miss the slot.
- **Not finality.** The leader can still skip its slot, or the block can land on a fork.
- **BAM leaders only.** Non-BAM leaders, and BAM validators that have opted out, produce
  no preconfirmations.

## How to get access

The stream is distributed through Jito's partners, who handle pricing, onboarding and
support. You do not need an account with Jito.

- **Helius:** [pre-confirmations documentation](https://www.helius.dev/docs/pre-confirmations/overview)
- **Triton:** [customer onboarding](https://customers.triton.one/onboarding/)

## Learn more

- [Preconfirmations for searchers](https://bam.dev/docs/bam/preconfirmations/searchers/):
  what each update contains, and how to get access
- [Direct stream](https://bam.dev/docs/bam/preconfirmations/direct-stream/): the gRPC
  service, authentication and message format
- [Preconfirmations for validators](https://bam.dev/docs/bam/preconfirmations/validators/):
  how BAM validators earn from the stream
