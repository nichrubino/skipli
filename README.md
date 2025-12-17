
Introducing Skip.li — A Peer-to-Peer URL Shortener for a Freer Web

The modern web runs on links. We share them, shorten them, embed them, track them, and rely on third-party services to keep them alive. But URL shorteners — once simple utilities — have become centralized choke points: rate-limited, increasingly paywalled, and heavily data-collecting.

Skip.li was created from a very simple question:

    What if the shortest path between two URLs didn’t pass through a server at all? 

Skip.li is a peer-to-peer URL shortener powered entirely by WebRTC. No links are stored on servers. No backend processes your data. The destination URL lives only inside the browsers of the people who create or open the link. And as long as at least one peer is online for a given link, that link stays reachable.

Of course, this also means that some links may become temporarily unavailable if no one is hosting them. That’s the trade-off: you lose a bit of centralized “always-on” convenience, and gain a lot of control and independence.

Skip.li is not meant for the average, mainstream web user — not yet. It is built for people who love unusual architectures, who care about autonomy, and who enjoy exploring the edges of what the web can be. Developers, tinkerers, privacy enthusiasts, and those who believe that URL shorteners should not be part of the surveillance economy.

This article introduces the idea, not the implementation — the why behind Skip.li.
Why a Peer-to-Peer URL Shortener?

Short links were born as utilities, but have become dependencies. If a URL shortener raises prices, adds restrictions, changes its policies, or decides to prioritize only paid tiers, all your links are at the mercy of those decisions.

The problem is not just cost. It is control.

Traditional shorteners own:

    the storage
    the redirection logic
    your analytics
    your link lifetime
    and sometimes even your ability to export or keep everything self-hosted

Skip.li shifts ownership back to the user. Because if your browser can host a WebRTC connection, it can also host a link.

Your short URL doesn’t depend on:

    a storage bucket
    a database
    a hosting provider
    or a lifetime defined by someone else’s business model

Instead, the link exists as long as users keep it alive. Those who open a link automatically become temporary peers and help extend its lifespan. No account, no infrastructure, no payment tiers.

This is decentralization in the most literal sense: a network built entirely out of its own users.
How Skip.li Works — Conceptually

Skip.li uses a simple idea: when you create a short link, your browser becomes the canonical source of truth for that link.

Every link consists of:

    an alias
    the target URL
    a SHA-256 integrity hash (to ensure nobody can silently modify it)

Visitors who open your short URL connect via WebRTC to request the destination. If they get it, they temporarily store (cache) it and can serve it to others. Skip.li’s “pool” — a lightweight, rotating P2P group — ensures the network can still answer requests as long as at least one browser node is online and willing to host.

It’s not blockchain. It’s not IPFS. It’s not a distributed filesystem.

It’s just your browser, plus other people's browsers, forming a living network of links.
Open Code, But Not “Open Source” in the Traditional Sense

Skip.li does not hide its code. It cannot hide it — a P2P website without a backend must necessarily be transparent. Anyone can inspect it, reuse it, or modify it. And experimentation is strongly encouraged.

But Skip.li is not formalized as an open-source project with forks and multiple “official” variants. Why?

Because decentralization requires at least one trustworthy reference implementation.

Imagine someone clones Skip.li and modifies the validation logic. For example:

    changing destination URLs without hashing or integrity checks
    serving malicious redirects while pretending to be a neutral shortener
    accepting invalid or conflicting aliases
    rewriting URLs inside the network without users noticing

Users visiting “a Skip.li-style site” might believe they are opening the same kind of safe, verified short link, when in reality they are being redirected somewhere else entirely.

Skip.li therefore remains the official and recommended entry point into this particular P2P URL-shortening network. Not because code should be controlled, but because trust matters in a P2P environment where peers depend on each other’s integrity.
Security Without Server-Side Authority

In a fully decentralized system, security cannot rely on servers. Skip.li uses client-side integrity mechanisms such as:

    URL hashing (SHA-256): peers cannot alter a link without immediately failing verification.
    Peer validation: only nodes serving correct data are propagated through the network.
    No centralized redirection layer: there is no middle server that can rewrite where you are going.

The goal is simple: if you open a Skip.li link, you get exactly the URL that the creator intended — no more, no less.

We do not ask users to trust Skip.li’s servers, because Skip.li does not have servers that hold link data. The main trust boundary is the code of the website itself — which is why consistency, public review, and a stable reference implementation matter so much.
The Pool: A Voluntary Mesh of Helpers

Because browsers are not always online, Skip.li introduces the concept of a Pool Node — any user can become a helper in the network simply by visiting the Pool page.

Pool Nodes:

    cache and serve links for the network
    help visitors find a link even if the original creator is offline
    automatically elect a “host” among themselves to coordinate basic operations

Each node is free to define its own hosting policy. A node can decide:

    how many links it is willing to host
    how many kilobytes of data it is comfortable using for the cache
    which domains to accept, and which domains to block or blacklist

This means you can contribute resources to the network on your terms: minimal footprint, strict domain filtering, or more generous hosting for projects you trust.

This is optional, community-driven redundancy — not a central server, but a collective uptime layer made out of user browsers.

It’s a fundamentally different philosophy: availability through participation, not centralization.
The Road Ahead — Phase 1: Real Decentralization

Skip.li is live and functional today. But it is also in active development, with the first major milestone focused on eliminating the remaining dependencies and improving security.

The upcoming priorities include:
1. Replacing PeerJS

PeerJS is convenient, but it relies on external signaling infrastructure. Skip.li will migrate to:

    a custom WebRTC signaling system
    its own STUN / TURN servers
    a lightweight, open signaling approach that others can also deploy

This will ensure that Skip.li does not depend on third-party signaling providers for the core of its P2P network.
2. A More Robust and Autonomous Pool

We aim to:

    improve link discovery and reduce unnecessary peer traffic
    add stronger validation layers between nodes
    support more advanced hosting policies on each Pool Node
    experiment with optional encrypted pools for private groups or internal tools

3. Minimizing All External Dependencies

The goal is simple: the entire Skip.li ecosystem should survive even if the original website disappears — as long as people continue to share and host the code.

This is the philosophical core of the project.
Why Skip.li Exists

Skip.li is not trying to replace every traditional URL shortener. It is exploring a different world entirely:

    a world where links are not centrally stored
    where users host their own content, at least temporarily
    where no single company controls your redirections
    where infrastructure is replaced by cooperation
    where simplicity, privacy, and autonomy coexist

Peer-to-peer systems remind us that the web can be more than centralized platforms and gatekeepers. Skip.li is an experiment — but also a statement.

Because sometimes, the smallest pieces of the web deserve the most freedom.
Join the Experiment

If you are a developer, a P2P enthusiast, a researcher, or simply someone who enjoys unconventional web architectures, you are invited to try Skip.li, explore the Pool, inspect the code, and follow the upcoming technical updates.

Skip.li is not just a tool. It’s a question:

    What happens when even URL shortening becomes decentralized? 

We’re building the answer — one peer at a time.
