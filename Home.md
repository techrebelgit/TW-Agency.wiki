<h1>🧾 Product Requirements Document (PRD)</h1>
<h2>Project: Agency Escrow Template dApp</h2>
<h3>Version: 3.2 — Multi-Release Baseline (Tech Rebel, Agency, Client)</h3>
<h3>Audience: Open Source Developers / Tech Rebel Internal Team</h3>
<h3>Stack: Next.js + TypeScript + Trustless Work Blocks + Stellar (Freighter)</h3>
<hr>
<h2>🧠 Overview</h2>
<p><strong>Goal:</strong></p>
<p>Build a <strong>Trustless Work–powered escrow platform template</strong> that allows agencies and clients to collaborate through <strong>milestone-based contracts</strong> with <strong>per-milestone release of funds</strong>.</p>
<p>This template powers <strong>Tech Rebel’s decentralized agency operations</strong> and can be forked or white-labeled by other service organizations.</p>
<hr>
<h2>🎯 Core Objectives</h2>
<ol>
<li>Deliver a <strong>multi-release escrow dApp</strong> using <strong>Trustless Work Escrow Blocks</strong>.</li>
<li>Support <strong>three portals</strong> under one monorepo:
<ul>
<li><strong>HQ (techrebel.world)</strong> → Admin &amp; Analytics</li>
<li><strong>Agency (agency.techrebel.world)</strong> → Service Provider Portal</li>
<li><strong>Client (client.techrebel.world)</strong> → Customer Portal</li>
</ul>
</li>
<li>Maintain a <strong>single codebase</strong> with configurable mode switching.</li>
<li>Implement a <strong>milestone-based lifecycle</strong> (per-milestone approval and claim).</li>
<li>Keep architecture modular, auditable, and white-label ready.</li>
</ol>
<hr>
<h2>🧩 Ecosystem Context</h2>
<p>Built on <strong>Trustless Work’s Escrow Infrastructure</strong>, powered by:</p>
<ul>
<li><code>@trustless-work/blocks</code> (multi-release components)</li>
<li><code>WalletProvider</code> (Freighter integration)</li>
<li><code>ReactQueryClientProvider</code> (indexer cache)</li>
<li><code>TrustlessWorkProvider / EscrowProvider / Dialog Providers</code></li>
</ul>
<p>All portals share the same contract logic; differences are defined by config, copy, and navigation.</p>
<hr>
<h2>🔄 Escrow Lifecycle (Multi-Release)</h2>

Phase | Role | Action | Signature | State Transition
-- | -- | -- | -- | --
1. Initiation | Agency | Initialize Escrow | — | Escrow + milestones created
2. Funding | Client | Fund Escrow | Wallet TX | Milestones marked funded
3. Progress Update | Agency | Mark milestone done | Wallet TX | milestone → For Review
4. Approval | Client | Approve milestone | Wallet TX | milestone → Approved
5. Claim | Agency | Claim milestone(s) | Wallet TX | milestone(s) → Claimed; funds distributed
6. Repeat | — | — | — | until all milestones claimed
7. Closure | Contract | — | Auto | Escrow → Completed


<hr>
<h2>💸 Future Modes</h2>
<h3><strong>Single-Release (Lite Mode)</strong></h3>
<p>Optional simplified mode (future):</p>
<ul>
<li>
<p>Aggregates all milestones into a single total.</p>
</li>
<li>
<p>Client approves once; Agency claims once.</p>
</li>
<li>
<p>Activated with:</p>
<pre><code class="language-json">&quot;featureFlags&quot;: { &quot;releaseType&quot;: &quot;single&quot; }

</code></pre>
</li>
</ul>
<p>Recommended for freelancers or micro-projects.</p>
<hr>
<h2>🧭 Roadmap</h2>
<ol>
<li>Multi-Release MVP (current)</li>
<li>Yield-bearing escrows</li>
<li>Reputation system</li>
<li>AI-assisted approvals</li>
<li>Dispute Resolver</li>
<li>White-Label CLI deployer</li>
<li>Lite (Single-Release) template</li>
<li>Metrics API &amp; open analytics feed</li>
</ol>
<hr>
<h2>🏁 Definition of Done</h2>
<ul>
<li>End-to-end multi-milestone lifecycle functional.</li>
<li>Fees, receipts, and telemetry accurate.</li>
<li>Role actions mapped correctly per portal.</li>
<li>Mode switching via subdomain works.</li>
<li>Ready for open-source release and agency adoption.</li>
</ul>
<hr>
<p><strong>End of Document — PRD v3.2 (Multi-Release Baseline)</strong></p>
<hr>
<!-- notionvc: 282aff42-6b07-4249-ad38-70e7873b0798 -->