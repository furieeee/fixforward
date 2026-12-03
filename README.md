# FixForward

**Report. Organise. Resolve. Verify.**

Reporting a broken streetlight or a damaged campus walkway is often easy. Seeing who took responsibility, what they did, and whether the work actually helped is harder.

FixForward is a civic accountability platform for campus and neighbourhood communities. A report can be confirmed, claimed, and updated. A completion claim only becomes resolved after the reporter and two other eligible wallets confirm it, with no blocking dispute. The responsible wallet cannot verify its own work.

## Project status

Day 1 of the Gnome Tavern Hackathon build: [technical feasibility and next steps](docs/FEASIBILITY.md). There is no FixForward realm or frontend deployed yet.

The plan is a responsive React app backed by a Gno.land realm on Onyx Testnet. Reports, commitments, updates, and verification decisions will be on-chain. Photos stay off-chain; the realm records evidence references. Don't put home addresses or private information into public records. The chain records what wallets agreed to; it cannot prove an image is accurate, that a repair happened, or that distinct wallets belong to distinct people.
