# Native Merkle Commitments for Hash-Protected Outputs

Draft by Lucas Jorge Jeffrey. Not a BIP; shared for discussion and feedback.

A soft fork that keeps P2PKH, P2WPKH and P2SH-P2WPKH outputs with unrevealed keys spendable even if ECDSA/Schnorr keys become recoverable from public keys, by quantum or classical means. The owner relays a commitment to the wtxid of a signed transaction as a P2P message with a small proof of work; miners put a Merkle root of the commitments in the coinbase; from an enforcement height, these outputs spend only with a Merkle proof that the transaction was committed at least N blocks earlier.

- Full draft: [native-merkle-commitments.pdf](native-merkle-commitments.pdf)
- Online version: https://claude.ai/artifact/NMX4JkuvKoqYSX7DDQPUxE

**Use of AI.** I used Claude (an AI assistant) to research prior work, review the design, write the text and translate it into English. Design decisions and errors are mine.
