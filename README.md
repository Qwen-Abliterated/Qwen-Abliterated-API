# qwen abliterated for text workflows: test Qwen4 35B through an API

<table>
<tr>
<td width="180" valign="middle">
<img src="https://pomf2.lain.la/f/bc3it6bv.png" alt="NoRefuseAI — abliterated model API service logo" width="160" height="160" />
</td>
<td valign="middle">
<p>If you want Qwen abliterated access for a tool you already use, start by distinguishing API access from local deployment. NoRefuseAI supplies remote access to Qwen4 35B through an OpenAI-compatible interface. You bring the client and prompts; the service supplies connection details and a key. Its Telegram bot is for onboarding and deposits, not a hosted model chat.</p>
</td>
</tr>
</table>

<p>
  <a href="https://t.me/norefuseai_bot?start=git">
    <img src="https://img.shields.io/badge/NoRefuseAI-API_%2B_%240.50_trial-5865F2?style=for-the-badge&logo=telegram&logoColor=white" alt="Get a key and $0.50 trial balance for Qwen4 35B" />
  </a>
</p>

## A first experiment: preserve meaning while changing presentation

Text transformation is a useful candidate for a controlled trial because you can compare the answer directly with its source. Take a short internal-style instruction that you are allowed to share, remove sensitive details, and ask for a different presentation. For example, request a checklist that preserves prerequisites, exceptions, and the original sequence of actions.

This is a suggested way to assess Qwen4 35B, not a claim that every transformation will succeed. Define the must-keep details before seeing the response. Otherwise, polished language can distract from a missing condition or a changed number.

### Write an evaluation prompt with explicit boundaries

A prompt could ask: “Rewrite the supplied instructions as a checklist. Preserve every prerequisite and exception. Do not add a step that is absent from the source. If an instruction is ambiguous, identify it separately.” Supply your own source text after the instruction. This is ordinary prompt content, not a documented API schema or a guarantee of any structured-output feature.

Check the answer in two passes. First, compare individual facts and required actions. Second, read it as a new user would and look for ambiguities. A result can preserve the words while making the procedure harder to follow, so both checks matter.

## Qwen abliterated pricing: input is not the whole bill

The NoRefuseAI Qwen entry is **Qwen4 35B**. It costs **$0.10 per million input tokens** and **$0.30 per million output tokens**. This page does not advertise Qwen3 access or claim official affiliation with Qwen's authors.

To estimate a batch, total the tokens sent and the tokens generated separately:

`estimated USD = (input tokens / 1,000,000 × 0.10) + (output tokens / 1,000,000 × 0.30)`

For example, 200,000 input tokens plus 40,000 output tokens would cost $0.020 plus $0.012, or $0.032 at these rates. This arithmetic is not a forecast of the token counts in your application. Any additional request or revision needs to be included in the budget.

### Review cost per usable result

A low listed rate is useful, but a response that needs several revisions has a different total cost from a response accepted on the first attempt. Track how much work is needed to obtain an output you can use. Also account for the human review your task requires; token pricing alone is not a complete measure of suitability.

## Connect Qwen4 35B without a guessed endpoint

Open [the NoRefuseAI bot](https://t.me/norefuseai_bot?start=git) to obtain the API key and $0.50 trial credit. Copy the service's Base URL and exact Qwen4 35B identifier into your OpenAI-compatible client. The readable name on this page is not presented as an API model ID.

Before testing a complicated workflow, send a modest request whose answer you can inspect. If your application depends on additional API capabilities, verify them with the service and your client's documentation. An OpenAI-compatible connection does not by itself establish support for all optional features of every client.

Keep the key in the credential mechanism appropriate to your application rather than putting it in public examples. This is general integration hygiene, not a statement about how NoRefuseAI stores credentials. No provider logging, retention, or privacy policy is asserted here.

## Long context: capacity and accuracy are different questions

Qwen4 35B is listed with up to **1M tokens of context**. That does not mean a million-token generated answer, unlimited requests, or guaranteed recall of every detail. Confirm the applicable request and output constraints before relying on a large submission.

For a document trial, increase the source length in stages. Ask questions whose answers are located in different parts of the source and verify each against the original. If the answer imports an unsupported assumption, note it even when the conclusion sounds plausible. Use only material you are authorized to send to a remote API provider.

## Why weight modification does not replace review

Abliteration refers to a weight-level intervention aimed at suppressing refusal behavior. It is not simply a special persona prompt. A model can respond more readily and still misunderstand a task, fabricate a detail, or produce incorrect code. Neither the label nor a successful trial guarantees zero refusals or correctness for every future request.

NoRefuseAI resells third-party API access and is not the original model developer. This README is promotional product information rather than an independent evaluation. There are no downloadable weights or local inference instructions offered by this access product.

## Continuing after the trial

The minimum deposit is $5. Funding options are USDT TRC20 (Tron), USDT BEP20 (BSC), and ETH (Ethereum), without KYC or a bank card. Funds are credited automatically after network confirmation. The first deposit of $20 or more receives a one-time $5 bonus.

Use the initial trial to establish whether your text workflow survives real scrutiny: preserved facts, acceptable instructions, a working client connection, and a token budget you understand. Those observations are a stronger basis for choosing Qwen4 35B than a family name or an attractive rate alone.
