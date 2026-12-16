---
layout: default
title: Contact
---

<h1>Contact</h1>
<p>Feel free to reach out regarding data science roles, neuroscience collaborations, or open-source projects.</p>

<form action="https://api.web3forms.com/submit" method="POST" style="display: grid; gap: 1rem; max-width: 520px;">
  <!-- Public access key only — your email stays private -->
  <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
  
  <!-- Optional: custom email subject line when it arrives in your inbox -->
  <input type="hidden" name="subject" value="New message from benayb.github.io">

  <!-- Honeypot spam protection (invisible to humans, traps bots) -->
  <input type="checkbox" name="botcheck" style="display: none;">

  <label>
    Name<br>
    <input type="text" name="name" required style="width: 100%; padding: 0.5rem;">
  </label>

  <label>
    Email<br>
    <input type="email" name="email" required style="width: 100%; padding: 0.5rem;">
  </label>

  <label>
    Message<br>
    <textarea name="message" rows="5" required style="width: 100%; padding: 0.5rem;"></textarea>
  </label>

  <button type="submit" style="width: fit-content; padding: 0.5rem 1.25rem; cursor: pointer;">
    Send Message
  </button>
</form>
