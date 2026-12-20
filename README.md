<p align="center">
  <img src="assets/banner.png" alt="P K Sangameswar banner" width="100%" />
</p>

<h2 align="center">Hi 👋, I'm Sangameswar</h2>

<h3 align="center">AI Intern @ Titan Company Ltd. · M.Tech Artificial Intelligence</h3>

<p align="center">
  <a href="https://github.com/PK-SANGAMESWAR">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1200&color=FFFFFF&center=true&vCenter=true&width=520&lines=Just+train+it.+Then+evaluate+it.;Spatio-temporal+GNNs+%C2%B7+LLMs+%C2%B7+RAG;Presented+at+ICMLDE+2026+(Elsevier)" alt="Typing SVG" />
  </a>
</p>

<p align="center">Building reliable, scalable AI systems — from graph models to evaluated LLM apps.</p>

<p align="center">
  <a href="https://linkedin.com/in/pk-sangameswar"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:sangameswarpk@gmail.com"><img src="https://img.shields.io/badge/Email-000000?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/PK-SANGAMESWAR/PK-Sangameswar/blob/main/assets/resume.pdf"><img src="https://img.shields.io/badge/Résumé-FFFFFF?style=for-the-badge&logo=readdotcv&logoColor=black" alt="Resume" /></a>
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#research">Research</a> ·
  <a href="#projects">Projects</a> ·
  <a href="#experience">Experience</a> ·
  <a href="#education">Education</a> ·
  <a href="#skills">Skills</a> ·
  <a href="#contact">Contact</a>
</p>

---

<a id="about"></a>
<h3 align="center">🚀 About Me</h3>

<img align="right" width="250" src="assets/about.png" alt="pixel chip art" />

I'm **Sangameswar**, an AI engineer doing my M.Tech in Artificial Intelligence at **Amrita Vishwa Vidyapeetham**, and currently an **AI Intern at Titan Company Ltd.**

I research **spatio-temporal graph neural networks** for power-grid fault localization, and I build **LLM apps, RAG pipelines and AI agents**. I care a lot about **evaluation**: if it isn't measured, it isn't done.

| | |
|---|---|
| 💼 **Currently** | AI Intern, Titan Company Ltd. (Nov 2026 – Mar 2027) |
| 🎓 **Studying** | M.Tech AI, Amrita (2025 – 2027) |
| 🔬 **Research** | Sensor-robust spatio-temporal GNNs |
| 🛠️ **Building** | EvalLens, an evaluation framework for RAG |
| 📍 **Based in** | Kerala, India |
| 🤝 **Open to** | AI / ML engineering roles & research collaborations |

<br clear="right" />

---

<a id="research"></a>
<h3 align="center">📄 Research & Publications</h3>

> **Dropout-Aware Training for Sensor-Robust Fault Localization with Spatio-Temporal Graph Neural Networks**
> P K Sangameswar · *ICMLDE 2026, Procedia Computer Science (Elsevier)* · Presented · Proceedings to appear

Power grids lose sensors in the field. I showed that the most accurate STGNNs are often the *least* robust when µPMUs fail at inference time, and that a simple training change fixes it at no runtime cost.

---

<a id="projects"></a>
<h3 align="center">🔬 Featured Projects</h3>

<table>
  <tr>
    <td width="42%"><img src="assets/proj-stgnn.png" alt="Graph of a power grid with dropped sensors and a located fault" width="100%" /></td>
    <td>
      <b>Sensor-Dropout Robustness for STGNN Fault Localization</b><br />
      <sub>Jul 2026 – Aug 2026 · PyTorch Geometric · OpenDSS</sub>
      <ul>
        <li>Built a <b>1.65M-window</b> IEEE 123-bus fault corpus and benchmarked 5 STGNNs (GRU + RGCN / GraphSAGE / GATv2).</li>
        <li><b>0.846 macro-F1</b> on 26 fault-location classes with only 25 µPMUs.</li>
        <li>Dropout-aware training lifted retention at 40% sensor loss from <b>5.7% → 80.3%</b> (p &lt; 0.01), zero inference cost.</li>
      </ul>
      <a href="#research">Paper →</a>
    </td>
  </tr>
  <tr>
    <td width="42%"><img src="assets/proj-evallens.png" alt="Metric bars under a magnifying glass with a check mark" width="100%" /></td>
    <td>
      <b>EvalLens: RAG Evaluation Framework</b><br />
      <sub>Aug 2026 – Present · LangChain · ChromaDB · DeepEval · LangSmith</sub>
      <ul>
        <li>RAG assistant over course transcripts with a cross-encoder reranker: retrieval pass rate <b>80.0% → 86.7%</b>.</li>
        <li>7-layer eval suite, <b>93 metrics per run</b>: 0.97 faithfulness, 0.96 answer relevancy, 0.91 correctness.</li>
        <li>CI regression gate against an approved baseline, <b>146 offline tests</b>, live monitoring at $0.000298/query.</li>
      </ul>
      <a href="https://github.com/PK-SANGAMESWAR/EvalLens">Code →</a>
    </td>
  </tr>
  <tr>
    <td width="42%"><img src="assets/proj-reid.png" alt="Two people in detection boxes, one marked as a match" width="100%" /></td>
    <td>
      <b>Suspect Re-Identification System</b><br />
      <sub>Jan 2026 – Mar 2026 · PyTorch · YOLOv8 · TorchReID · OpenCV</sub>
      <ul>
        <li>Real-time two-stage video pipeline: <b>YOLOv8n</b> person detection + <b>OSNet-x1.0</b> re-identification.</li>
        <li>Closed-set watchlist of averaged <b>512-D embeddings</b>, matched with a calibrated Euclidean threshold.</li>
      </ul>
      <a href="https://github.com/PK-SANGAMESWAR/Terrorist-Reid">Code →</a>
    </td>
  </tr>
</table>

---

<a id="experience"></a>
<h3 align="center">💼 Experience</h3>

**AI Intern** · Titan Company Ltd. · AI Centre of Excellence (AI COE) · *Nov 2026 – Present*
- Building applied AI solutions with the AI COE team as part of a 4-month internship project.

**AI Intern** · Safe Software and Integrated Solutions Pvt. Ltd. · Palakkad · *Jun 2025 – Jul 2025*
- Designed an end-to-end **LLM-powered candidate screening system**: extracts 10+ attributes per candidate and generates 5–10 role-specific interview questions.
- Built a feature extraction and scoring pipeline matching profiles to job requirements for zero-touch screening.

**Web Development & Database Intern** · Lytty Ventures Pvt. Ltd. · Palakkad · *Jul 2024*
- Wrote SQL reporting queries over a 1,000+ record employee database and built HTML interfaces under Git/GitHub.

---

<a id="education"></a>
<h3 align="center">🎓 Education</h3>

| Degree | Institution | Years | CGPA |
|---|---|---|---|
| M.Tech, Artificial Intelligence | Amrita Vishwa Vidyapeetham | 2025 – 2027 (expected) | 7.7 / 10 |
| B.Tech, Computer Science & Engineering | Ahalia School of Engineering and Technology | 2021 – 2025 | 7.27 / 10 |

---

<a id="skills"></a>
<h3 align="center">💻 Skills</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv,postgres,sqlite,git,github,html,css,js&perline=12" alt="Tech stack icons" />
</p>

| Area | Tools |
|---|---|
| **LLM & AI Engineering** | ![LangChain](https://img.shields.io/badge/LangChain-000000?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-000000?style=flat-square&logo=langgraph&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-000000?style=flat-square&logo=huggingface&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-000000?style=flat-square) ![DeepEval](https://img.shields.io/badge/DeepEval-000000?style=flat-square) ![LangSmith](https://img.shields.io/badge/LangSmith-000000?style=flat-square&logo=langchain&logoColor=white) |
| **ML / Deep Learning** | ![PyTorch](https://img.shields.io/badge/PyTorch-000000?style=flat-square&logo=pytorch&logoColor=white) ![PyG](https://img.shields.io/badge/PyTorch%20Geometric-000000?style=flat-square&logo=pyg&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-000000?style=flat-square&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-000000?style=flat-square&logo=keras&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-000000?style=flat-square&logo=scikitlearn&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-000000?style=flat-square&logo=opencv&logoColor=white) |
| **Data & Tools** | ![NumPy](https://img.shields.io/badge/NumPy-000000?style=flat-square&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-000000?style=flat-square&logo=pandas&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-000000?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-000000?style=flat-square&logo=sqlite&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-000000?style=flat-square&logo=neo4j&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-000000?style=flat-square&logo=streamlit&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-000000?style=flat-square&logo=pytest&logoColor=white) |
| **Languages** | Python · SQL · HTML · CSS · C (basics) · JavaScript (basics) |

---

<h3 align="center">🏆 Certifications & Achievements</h3>

- 📜 **OCI 2025 Certified AI Foundations Associate**, Oracle
- 📜 **Advanced RAG**, CampusX · **AI Agents**, Hugging Face
- 🏅 **M.Tech AI Scholarship**, Amrita Vishwa Vidyapeetham
- 👥 **Department Association President** (2024–25), led a 10-member team

---

<h3 align="center">📊 GitHub Stats</h3>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=PK-SANGAMESWAR&theme=dark&hide_border=true&background=0D1117&ring=FFFFFF&fire=FFFFFF&currStreakLabel=FFFFFF" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=PK-SANGAMESWAR&bg_color=0D1117&color=FFFFFF&line=FFFFFF&point=FFFFFF&area=true&area_color=FFFFFF&hide_border=true" alt="Activity graph" width="100%" />
</p>

---

<a id="contact"></a>
<h3 align="center">🤝 Let's Connect</h3>

<p align="center">
  Working on graph ML, LLM evaluation or RAG? I'd love to talk.<br /><br />
  <a href="https://github.com/PK-SANGAMESWAR"><img src="https://skillicons.dev/icons?i=github" alt="GitHub" /></a>
  <a href="https://linkedin.com/in/pk-sangameswar"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn" /></a>
  <a href="mailto:sangameswarpk@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=PK-SANGAMESWAR&color=000000&style=flat-square&label=Profile+views" alt="Profile views" />
</p>
