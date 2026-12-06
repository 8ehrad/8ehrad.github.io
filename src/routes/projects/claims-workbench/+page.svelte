<script lang="ts">
	import { base } from '$app/paths';
	import { claimsWorkbench } from '$lib/data/portfolio';

	const claimScreenshot = `${base}/images/claims-workbench/claim-review.jpg`;
</script>

<svelte:head>
	<title>Claims Workbench — Behrad Zabihi</title>
	<meta name="description" content={claimsWorkbench.description} />
</svelte:head>

<article class="shell case-study">
	<header class="case-header">
		<a class="back-link" href="/#work">← Selected work</a>
		<p class="section-label">{claimsWorkbench.eyebrow}</p>
		<h1>{claimsWorkbench.name}</h1>
		<p class="lede">{claimsWorkbench.description}</p>
		<div class="tag-list" aria-label="Technology stack">
			{#each claimsWorkbench.stack as technology}<span>{technology}</span>{/each}
		</div>
		<nav class="case-nav" aria-label="Case study sections">
			<a class="button primary" href="#walkthrough">Walk through a claim</a>
			<a class="button secondary" href="#architecture">Explore the architecture</a>
		</nav>
	</header>

	<section id="walkthrough" class="case-section" aria-labelledby="walkthrough-title">
		<h2 id="walkthrough-title">From intake to sign-off</h2>
		<p>This walkthrough uses a synthetic trip-cancellation claim from the demo dataset. A tornado made the traveller’s home uninhabitable, so they cancelled a prepaid trip.</p>
		<div class="walkthrough">
			<ol class="steps">
				<li><strong>Screen and investigate.</strong> A separate model screens the incoming claim text for embedded instructions. The claim agent then reviews the county notice, supplier records and the relevant policy wording, recording the evidence it used.</li>
				<li><strong>Calculate and record.</strong> The agent proposes an approval under the trip-cancellation clause. FastAPI applies the policy limits and deducts the airline credit. The approval amount must match the backend’s saved calculation.</li>
				<li><strong>Pause for review.</strong> The payout exceeds the demo’s $1,000 approval threshold. LangGraph saves progress and waits for a senior handler to sign off or return the decision with a review note.</li>
				<li><strong>Confirm in Copilot.</strong> A senior handler can request sign-off in the sidebar. The Copilot shows a confirmation card populated from the saved decision. After explicit confirmation, the backend rechecks permission and claim state before recording the simulated payment.</li>
			</ol>
			<aside class="claim-summary" aria-labelledby="claim-summary-title">
				<p class="section-label">Synthetic claim CLM-1008</p>
				<h3 id="claim-summary-title">Trip cancellation</h3>
				<dl>
					<div><dt>Prepaid trip costs</dt><dd>$2,440</dd></div>
					<div><dt>Airline credit</dt><dd>−$200</dd></div>
					<div class="payout"><dt>Calculated payout</dt><dd>$2,240</dd></div>
				</dl>
				<p class="claim-status">Waiting for senior sign-off</p>
			</aside>
		</div>
		<figure class="app-screenshot">
			<a href={claimScreenshot} aria-label="Open full-size Claims Workbench screenshot">
				<img src={claimScreenshot} width="1440" height="900" loading="lazy" alt="Claims Workbench dashboard showing the synthetic trip-cancellation claim, its itemised $2,240 payout, senior sign-off controls and the Copilot sidebar." />
			</a>
			<figcaption>The dashboard shows the payout calculation alongside the decision and sign-off controls.</figcaption>
		</figure>
	</section>

	<section id="architecture" class="case-section" aria-labelledby="architecture-title">
		<h2 id="architecture-title">Architecture</h2>
		<p>The React dashboard shows queue state, policy evidence, tool activity, decisions and payment history. The claim agent investigates and recommends an outcome. FastAPI and PostgreSQL own the workflow record, authorisation and simulated payments.</p>
		<div class="component-grid">
			<section class="component">
				<h3>Durable claim processing</h3>
				<p>A dispatcher fans out work with bounded concurrency. Each claim runs on a LangGraph thread with synchronous PostgreSQL checkpoints. Transient failures retry from saved progress, and heartbeats let a later dispatch recover stale work. A sign-off or send-back resumes the graph, with the review note available during reassessment.</p>
			</section>
			<section class="component">
				<h3>Scoped retrieval and provenance</h3>
				<p>A stateless MCP service exposes seven read-only tools for policy and manual search, full-section reads, plan limits, claim rules, term definitions, field descriptions and reference data. Runtime context scopes claim, policy and customer lookups. Tool results carry source references that the dashboard displays alongside the decision.</p>
			</section>
			<section class="component">
				<h3>Deterministic payouts</h3>
				<p>The backend calculates covered amounts from expense lines, item limits, benefit caps, deductibles and third-party refunds. It validates decisions against saved calculations. Idempotent writes and conditional state transitions protect against replayed payments and competing handler actions.</p>
			</section>
			<section class="component">
				<h3>Handler-scoped Copilot</h3>
				<p>A separate LangGraph graph uses typed tools and forwards the signed-in handler’s Supabase JWT to the API. It persists conversation history and shows tool results in the sidebar. The JWT stays in runtime context, outside checkpoints. The claim agent uses a separate API key for agent-only operations. Explicit confirmation and a backend role check govern payout sign-off.</p>
			</section>
			<section class="component">
				<h3>AWS deployment</h3>
				<p>A Lambda serves FastAPI and the React build. Separate Bedrock AgentCore runtimes execute the claim agent and Copilot. AgentCore Gateway uses SigV4 and its own payment cap for tool calls. The read-only MCP service runs behind an IAM-authenticated Lambda URL. OpenRouter supplies model calls, with optional AgentCore Memory for customer and handler context.</p>
			</section>
			<section class="component">
				<h3>Operational visibility</h3>
				<p>The app records run and turn status, heartbeats, tool results and refusals, token usage, provider-reported costs and elapsed time. PostgreSQL keeps the claim and audit records. CloudWatch captures Lambda and AgentCore runtime logs.</p>
			</section>
		</div>
	</section>

	<section class="case-section" aria-labelledby="evaluation-title">
		<h2 id="evaluation-title">Evaluation and regression control</h2>
		<p>Evaluation runs copy labelled synthetic claims into an isolated queue and disable customer memory. Handler decisions and rationale stay outside the claim agent’s tools. The scoreboard tracks decision agreement, payout accuracy within $1, simulated cost of mistakes, straight-through rate, model cost and processing time per claim. The Jev Decisions judge grades explanations against handler rationale and policy references.</p>
		<p>An improvement agent reviews evaluation misses and proposes changes to instructions, models, reasoning settings or the processing recipe. A human reviews each proposal. Code keeps a new version only when it meets held-out objectives, beats the configured noise margin on at least one measure and stays within regression tolerances on the others.</p>
		<dl class="verification" aria-label="Documented software verification results">
			<div><dt>Python tests</dt><dd>843</dd></div>
			<div><dt>Frontend unit tests</dt><dd>178</dd></div>
			<div><dt>Playwright checks</dt><dd>32</dd></div>
		</dl>
		<p class="verification-note">The repository’s November 2026 verification used synthetic data, stub models and local service stand-ins to exercise software behaviour and packaging.</p>
	</section>
</article>

<style>
	.case-study { max-width: 1050px; padding-top: clamp(106px, 12vw, 160px); padding-bottom: 96px; }
	.case-header { padding-bottom: 48px; }
	.back-link { display: inline-block; margin-bottom: 34px; color: var(--muted); font-size: 13px; text-decoration: none; }
	.back-link:hover { color: var(--lime); }
	.case-header .section-label { text-transform: uppercase; }
	h1 { margin: 0; font-size: clamp(46px, 8vw, 94px); line-height: 1; letter-spacing: -.07em; }
	.lede { max-width: 700px; margin: 24px 0 0; color: var(--secondary-text); font-size: clamp(16px, 2vw, 20px); line-height: 1.7; }
	.tag-list span { font-size: 10px; }
	.case-nav { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 26px; }
	.case-section { padding: 38px 0; border-top: 1px solid var(--line); }
	h2 { margin: 0 0 15px; font-size: clamp(28px, 4vw, 46px); letter-spacing: -.055em; }
	.case-section p, .steps { color: var(--secondary-text); font-size: 15px; line-height: 1.7; }
	.case-section > p { max-width: 79ch; margin: 0 0 14px; }
	.walkthrough { display: grid; grid-template-columns: minmax(0, 1.65fr) minmax(0, 1fr); align-items: start; gap: 24px; margin-top: 22px; }
	.steps { display: grid; gap: 12px; margin: 0; padding-left: 22px; }
	.steps li { padding-left: 5px; }
	.steps li::marker { color: var(--lime); font-family: var(--font-mono); }
	.steps strong { color: var(--text); }
	.component-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; margin-top: 24px; }
	.component, .claim-summary { padding: clamp(16px, 2.5vw, 25px); border: 1px solid var(--line); border-radius: 16px; background: var(--panel); }
	h3 { margin: 0 0 8px; font-size: 19px; letter-spacing: -.025em; }
	.component p { margin: 0; font-size: 14px; }
	.claim-summary .section-label { margin: 0 0 8px; color: var(--lime); font-size: 10px; text-transform: uppercase; }
	.claim-summary dl { margin: 16px 0; font-size: 13px; }
	.claim-summary dl div { display: flex; justify-content: space-between; gap: 8px; padding: 7px 0; }
	.claim-summary dd { margin: 0; font-family: var(--font-mono); }
	.payout { margin-top: 4px; border-top: 1px solid var(--line); font-weight: 700; }
	.claim-summary .claim-status { margin: 0; color: var(--lime); font-size: 12px; }
	.app-screenshot { margin: 28px 0 0; }
	.app-screenshot a { display: block; border-radius: 14px; }
	.app-screenshot img { display: block; width: 100%; height: auto; border: 1px solid var(--line); border-radius: inherit; }
	.app-screenshot figcaption { margin-top: 10px; color: var(--muted); font-size: 13px; }
	.verification { display: flex; flex-wrap: wrap; gap: 22px 42px; margin: 24px 0 12px; }
	.verification div { display: flex; flex-direction: column-reverse; gap: 4px; }
	.verification dt { color: var(--secondary-text); font-size: 12px; }
	.verification dd { margin: 0; color: var(--lime); font-size: 25px; font-weight: 700; }
	.case-section .verification-note { color: var(--muted); font-size: 13px; }

	@media (max-width: 680px) {
		.walkthrough, .component-grid { grid-template-columns: minmax(0, 1fr); }
		.case-study { padding-bottom: 55px; }
	}
</style>
