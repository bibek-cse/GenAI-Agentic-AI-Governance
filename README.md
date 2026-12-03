# Generative AI & Agentic AI for Governance

### *The Double-Edged Sword of Modern AI*

**▶ Live presentation: [bibek-cse.github.io/GenAI-Agentic-AI-Governance](https://bibek-cse.github.io/GenAI-Agentic-AI-Governance/)**

A 2-hour, 82-slide technical training deck for defence technical officers, directors and IES officers. It runs in any modern browser, with built-in animations, real training-run videos and speaker notes.

**Presenter:** Dr. Chandranath Adak, CVPR Lab, Dept. of CSE, IIT Patna
**Prepared by:** Bibek Das ([@bibek-cse](https://github.com/bibek-cse)), CVPR Lab, IIT Patna
**Programme:** Bihar Institute of Public Administration and Rural Development

[![Title slide](assets/preview.jpg)](https://bibek-cse.github.io/GenAI-Agentic-AI-Governance/)

---

## What the talk covers

The talk follows one thread: how today's generative and agentic AI is built, how it is misused, and how AI is used to guard AI.

| Slides | Section |
|---:|---|
| 1–5 | **Opening:** live test (spot the fake photo, video and ID document) and the answer key |
| 6–19 | **The dark side:** real case files (voice clones in elections, executive impersonation, fake evidence, health, defence) and a sector × modality threat matrix |
| 20–22 | **History:** from Turing to agents, and eight equations that built today's AI |
| 23–25 | **AI domains:** AI ⊃ ML ⊃ DL ⊃ Generative AI, and where agentic AI fits |
| 26–28 | **Backpropagation:** the forward pass, gradients and learning |
| 29–31 | **CNN:** convolution, and from seeing to creating |
| 32–34 | **Deep learning:** AlexNet and why depth works |
| 35–38 | **GAN:** the minimax game, with a real training run |
| 39–42 | **Diffusion:** forward noising, reverse denoising, U-Net and industry uses |
| 43–46 | **Transformer:** attention, tokens and scaling |
| 47–48 | **Diffusion Transformer (DiT)** |
| 49–50 | **Super-resolution:** handwriting and forensic documents |
| 51–54 | **LLM / VLM:** pre-train → fine-tune → align, VLM crowd counting, RAG |
| 55–58 | **Agents:** POMDP view, the ReAct loop, Claude as an agent, levels of autonomy |
| 59–62 | **LVLM agents:** agents that see, why a human checkpoint is needed, risks and controls |
| 63–68 | **Passive detection:** forensic tells, frequency traces, SIDA (CVPR 2025), where detectors fail |
| 69–73 | **Proactive defence:** diffusion-latent watermarking (ICPR 2026), Glaze, adversarial robustness |
| 74–77 | **Source attribution:** SAiW (Source-Attributable Invisible Watermarking): architecture, encoder and decoder |
| 78–82 | **Closing:** key takeaways, the CVPR Lab team and collaborators, references, Q&A |

<p align="center">
  <img src="assets/threat-matrix.jpg" width="49%" alt="Threat matrix slide">
  <img src="assets/gan.jpg" width="49%" alt="GAN maths slide">
</p>
<p align="center">
  <img src="assets/agent.jpg" width="49%" alt="Claude as an agent slide">
</p>

## How to present

| Key / gesture | Action |
|---|---|
| `→` · `Space` · `PageDown` · click right edge | next slide |
| `←` · `PageUp` · click left edge | previous slide |
| swipe left / right | next / previous (phone, tablet) |
| `F` | full screen |
| `G` | grid of all slides (click one to jump) |
| `N` | speaker notes |
| `Home` / `End` | first / last slide |

* **Videos and animations** start on their own when you reach a slide (muted, looping). **Click a video** to restart it with sound; click again to pause.
* The two news clips on the *"REAL or FAKE?"* slides (9–10) play **with sound** when you arrive.
* **Deep links:** add `#n` to the address to open slide *n*, e.g. [`…/#36`](https://bibek-cse.github.io/GenAI-Agentic-AI-Governance/#36).
* Works best in **Chrome, Edge, Safari or Firefox**. The first load downloads about 65 MB of media; after that, slides change instantly.

## Repository layout

```
index.html    the whole deck: 82 slides + viewer (no build step, no dependencies)
media/        images, figures and MP4 videos used by the slides
assets/       preview images for this README
.nojekyll     serve files as-is on GitHub Pages
```

To run it offline, download the repository and open `index.html`; no server is needed.

## Hosting on GitHub Pages

**Settings → Pages → Build and deployment →** Source: *Deploy from a branch*, Branch: `main`, Folder: `/ (root)`.

## Notes on content

* The deck shows real-world news coverage of deepfake incidents for training purposes; each slide names its sources.
* Face-swap and watermarking demos use photos of volunteers who consented to their use in this training.
* Figures from published papers (SIDA, Glaze, SAiW, ICPR 2026) are credited on their slides and in the references (slide 81).

## Citation

If you use the SAiW material, please cite:

> B. Das, C. Adak, S. Chattopadhyay, Z. Akhtar and S. Dutta, "SAiW: Source-Attributable Invisible Watermarking for Proactive Deepfake Defense," *IEEE TBIOM*, 2026.

---

<sub>© CVPR Lab, IIT Patna · [Group page](https://sites.google.com/view/cadak/group)</sub>
