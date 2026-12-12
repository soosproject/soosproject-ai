---
title: Early Adopter Program — SOOS
description: Invite-only early access to the SOOS agentic AI operating system for developers building agentic apps and services. First developer builds January 2027.
---

<script setup>
import { ref } from 'vue'
const FORMSPREE_ID = 'xnjyzzbv'
const form = ref({ name: '', email: '', organization: '', role: '', building: '', stack: '' })
const state = ref('idle')
async function submit () {
  const f = form.value
  if (!f.name.trim() || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(f.email.trim()) || !f.building.trim()) { state.value = 'invalid'; return }
  state.value = 'sending'
  try {
    const res = await fetch(`https://formspree.io/f/${FORMSPREE_ID}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
      body: JSON.stringify({ ...f, _subject: 'SOOS Early Adopter Program application (soosproject.ai)' })
    })
    if (!res.ok) throw new Error()
    state.value = 'sent'
  } catch (e) { state.value = 'error' }
}
</script>

# SOOS Early Adopter Program

**Build agentic apps that enterprises can trust, on an operating system that governs agents for you.**

Many teams building AI agents end up writing their own mandate handling, revocation, audit logging and human escalation, or drafting protocols of their own, because there is no operating system to build on. SOOS is that operating system. Your app runs on it; the kernel handles intent, mandates, delegation, revocation, audit and escalation, using the open protocols on this site.

The program is **invite-only**. The first developer builds go to participants in **January 2027**.

## What participants get

| Included | What it gives you |
|---|---|
| **SDK and documentation** | Build agentic apps against the SOOS kernel without implementing the protocols yourself |
| **Local kernel developer build** | Run the kernel on your own machine for development and testing |
| **Hosted sandbox** | Try your app against a running kernel without setting one up |
| **Sample apps** | Working examples to start from, including cross-domain agent suspension and audit |
| **Direct line to the authors** | Design questions answered by the people writing the kernel and the specifications |

## Who it is for

- **App and service developers** building agents for enterprises that need to show their AI is under control
- **Systems integrators** who deliver agentic AI to regulated or mission-critical customers
- **Standards implementers** working on agent identity, accountability or shared signals who want a running system to test against

## What we ask

- Build something real on SOOS, even something small
- Tell us what breaks and what's missing, through GitHub issues or directly
- Accept that early builds will change. Interfaces are not frozen before v1.0

As participants grow into production, the SOOS managed service will be available to run the kernel for them.

## How it relates to the open specifications

The SOOS protocols are open IETF Internet-Drafts, and you never need SOOS to implement them. The program gives you a working operating system that already implements them, so you can build your product instead of the plumbing. See the [drafts](/drafts) and the [vendor-neutral frameworks](https://soosproject.com/frameworks/).

## Apply

<div class="ea-form" v-if="state !== 'sent'">
  <label>Name *<input v-model="form.name" autocomplete="name"></label>
  <label>Email *<input v-model="form.email" type="email" autocomplete="email"></label>
  <label>Organization<input v-model="form.organization" autocomplete="organization"></label>
  <label>You are
    <select v-model="form.role">
      <option value="">Choose one</option>
      <option>App or service developer</option>
      <option>Systems integrator</option>
      <option>Enterprise team</option>
      <option>Standards implementer or researcher</option>
      <option>Other</option>
    </select>
  </label>
  <label>What do you want to build on SOOS? *<textarea v-model="form.building" rows="4"></textarea></label>
  <label>Your stack (languages, clouds, LLMs)<input v-model="form.stack"></label>
  <button type="button" @click="submit" :disabled="state === 'sending'">{{ state === 'sending' ? 'Sending…' : 'Apply' }}</button>
  <p class="ea-msg" v-if="state === 'invalid'">Please give your name, a valid email and what you want to build.</p>
  <p class="ea-msg" v-if="state === 'error'">Something went wrong. Please try again, or email tomsato@myauberge.jp.</p>
  <p class="ea-note">We use these details only to run the program. Places are limited.</p>
</div>
<p class="ea-done" v-else>Thank you. We have your application and will reply by email.</p>

Questions: tomsato@myauberge.jp

<style>
.ea-form{display:grid;gap:14px;max-width:560px;margin-top:16px}
.ea-form label{display:grid;gap:6px;font-size:14px;font-weight:600}
.ea-form input,.ea-form select,.ea-form textarea{font:inherit;font-weight:400;padding:8px 12px;border:1px solid var(--vp-c-divider);border-radius:8px;background:var(--vp-c-bg)}
.ea-form button{justify-self:start;padding:8px 22px;border-radius:20px;border:0;background:var(--vp-c-brand-1);color:#fff;font-weight:600;cursor:pointer}
.ea-form button:disabled{opacity:.6}
.ea-msg{color:#b42318;font-size:14px;margin:0}
.ea-note{font-size:13px;color:var(--vp-c-text-3);margin:0}
.ea-done{color:var(--vp-c-brand-1);font-weight:600}
</style>
