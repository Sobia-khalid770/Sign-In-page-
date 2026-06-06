# Dark Signup Form

A sleek, animated signup UI built with pure HTML, CSS, and vanilla JS. No frameworks. No build tools. Just open and ship.

---

## What's Inside

**Animated grid background** that drifts slowly — gives it that coded-from-scratch terminal feel.

**Glowing corner orbs** that float in the background for depth and atmosphere.

**4 form fields** — Name, Email, Phone, and Password — each with an icon and smooth focus states.

**Live password strength bar** that fills up and shifts color as you type: red → orange → yellow → green.

**Show/hide password toggle** on the password field.

**Loading state** — the submit button turns into a spinner while the form processes.

**Success screen** — full panel swap with a green checkmark after signup.

**Error toasts** — pop up in the corner if a field is empty or the email format is wrong.

---

## Getting Started

```bash
git clone https://github.com/Sobia-khalid770/dark-signup-form.git
cd dark-signup-form
open index.html
```

That's it. No npm install, no bundler, no config.

---

## Customization

| Thing to change | Where to find it |
|---|---|
| Glow colors | CSS variables at the top of `<style>` |
| Grid animation speed | `animation-duration` on `.grid-bg` |
| Orb positions | `.orb-1` and `.orb-2` in CSS |
| Password strength logic | `getStrength()` in `<script>` |
| What happens on success | `showSuccess()` function |
| Toast display duration | `setTimeout` inside `showToast()` |

---

## Stack

Pure HTML + CSS + JavaScript. One file. Zero dependencies.

---

## License

MIT — do whatever you want with it.
