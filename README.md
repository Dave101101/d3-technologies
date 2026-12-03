# D³ Technologies

Personal studio site of David Ibukun Samuel (D³ — Dave De Developer): work, experience and contact. A single static page, deployed on Vercel.

- `index.html`: the whole site

To connect a domain: Vercel → this project → Settings → Domains → Add.

## Interactions
Hover effects only run on devices with a mouse. Every button and link also responds to taps. Timings are 160–340 ms, and everything uses CSS transitions plus a small script (the site has no React, so Framer Motion isn't used). If a visitor has reduced motion turned on, the animations switch off.
The contact form checks each field, then opens the visitor's email app with the message already written. To receive messages directly instead, point the form at a form service such as Formspree.
