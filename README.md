<div align="center">
  <img src="./assets/banner.svg" alt="Praveen Kumar Karlapudi — AI/ML, Distributed Systems & Product Engineering" width="100%" />

  <br /><br />

  <a href="mailto:praveenkumar1782o@gmail.com">
    <img src="https://img.shields.io/badge/Email-praveenkumar1782o%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://enterprise-semantic-file-manager.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-Semantic_File_Manager-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/IIT_Kharagpur-Kharagpur%2C_India-6366F1?style=for-the-badge&logo=google-scholar&logoColor=white" alt="IIT Kharagpur" />
</div>

<br />

> **Dual-Degree Engineer at IIT Kharagpur** bridging **AI / Reinforcement Learning**, **Distributed Backend & Network Systems**, and **Product-Driven Full-Stack Engineering**. I build end-to-end systems — from physics-coupled PyTorch RL agents and C/Python low-latency networking to containerized vector-search platforms and user-validated product interfaces.

---

## At a Glance — Engineering Highlights

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>AI, RL &amp; Agents</h3>
      <ul>
        <li><strong>Boiler Digital Twin PdM:</strong> 100-bar ASME thermodynamic twin + PyTorch Dueling DDQN &amp; PPO</li>
        <li><strong>Topology Optimization (BTP):</strong> Sparse FEA + Gymnasium PPO agent with <strong>43 passing pytest tests</strong></li>
        <li><strong>Mana-Agent:</strong> 5-agent Gemini/DeepSeek research-to-PPTX pipeline</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>Systems &amp; Infrastructure</h3>
      <ul>
        <li><strong>Semantic File Manager:</strong> Dockerized FastAPI + Celery + Redis + HNSW search (<strong>&lt;60ms</strong> KNN retrieval, <strong>4×</strong> Huffman throughput)</li>
        <li><strong>Real-Time FEC Transport:</strong> C/Python 19ms pacer achieving <strong>70ms</strong> playout delay &amp; <strong>0.13%</strong> deadline misses</li>
        <li><strong>KGP PEQP Portal:</strong> Instant search across <strong>10,642+</strong> exam papers</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>Product &amp; Full-Stack</h3>
      <ul>
        <li><strong>RouteWeaver:</strong> Elliptic corridor graph search for multi-leg Indian Railways + Chart.js PM case study</li>
        <li><strong>ItemShare Case Study:</strong> React + Recharts PM dashboard (TAM, MoSCoW, GTM, A/B testing)</li>
        <li><strong>3D &amp; Interactive UI:</strong> Blender 4.5 EEVEE Next campus workflow simulation + React/JS apps</li>
      </ul>
    </td>
  </tr>
</table>

---

## Featured Projects

### 1. AI, Reinforcement Learning & Multi-Agent Systems

| Project | Summary & Engineering Impact | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[boiler-digital-twin-rl-pdm](https://github.com/praveenantemass123/boiler-digital-twin-rl-pdm)** | Autonomous predictive maintenance combining a first-principles **100-bar / 510°C thermodynamic boiler digital twin** (ASME Section I wall thinning, Larson-Miller creep, soot fouling) with **PyTorch Dueling DDQN & PPO**, benchmarked against Run-to-Failure, Periodic, and CBM baselines in a live Streamlit dashboard. | `Python` `PyTorch` `Gymnasium` `Streamlit` `Kalman Filter` | [Repo](https://github.com/praveenantemass123/boiler-digital-twin-rl-pdm) |
| **[topology-optimization-rl](https://github.com/praveenantemass123/topology-optimization-rl)** | **IIT Kharagpur BTP:** Deep RL framework generating near-SIMP-quality 2D structural topologies in a single forward pass for unseen load cases. Built with a custom Q4 bilinear **sparse COO/CSC FEA solver**, Gymnasium 4-channel tensor env, CNN Actor-Critic, and **43 automated tests**. | `Python` `PyTorch` `SciPy` `FEA` `Pytest` | [Repo](https://github.com/praveenantemass123/topology-optimization-rl) |
| **[Mana-Agent](https://github.com/praveenantemass123/Mana-Agent)** | Human-in-the-loop **5-agent AI pipeline** (`Researcher → Analyst → Slide Planner → Verifier → PPTX Generator`) orchestrating live web search and structured synthesis via **Google GenAI (Gemini)** & **DeepSeek** to generate formatted `.pptx` decks. | `Python` `Google GenAI` `DeepSeek` `Streamlit` `python-pptx` | [Repo](https://github.com/praveenantemass123/Mana-Agent) |

---

### 2. Distributed Systems, Networking & Full-Stack Platforms

| Project | Summary & Engineering Impact | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[enterprise-semantic-file-manager](https://github.com/praveenantemass123/enterprise-semantic-file-manager)** | Distributed microservices platform handling **10K+ files** with **FastAPI**, **Celery**, **Redis**, and **Next.js 14**. Features GIL-bypassing multiprocessing **Adaptive Huffman compression (4× throughput)**, parallel TF-IDF across **500MB+** text, and in-memory **HNSW vector search (`<60ms` KNN)**. | `FastAPI` `Next.js 14` `Celery` `Redis` `Docker` `HNSW` | [Repo](https://github.com/praveenantemass123/enterprise-semantic-file-manager) · [Live Demo](https://enterprise-semantic-file-manager.vercel.app) |
| **[plivo-systems-23MF3IM07](https://github.com/praveenantemass123/plivo-systems-23MF3IM07)** | Real-time media transport optimization in **C & Python**. Eliminated 3s burst-induced bufferbloat with a **4MB smoothing buffer**, high-precision `clock_gettime`/`usleep` **19ms packet pacer**, and Modulo-35 FEC — hitting **70ms playout delay**, **0.13% miss rate**, and **<2.0× bandwidth overhead**. | `C` `Python` `Sockets` `FEC` `Systems` | [Repo](https://github.com/praveenantemass123/plivo-systems-23MF3IM07) |
| **[IIT-Kgp-question-papers](https://github.com/praveenantemass123/IIT-Kgp-question-papers)** | High-speed search & discovery portal indexing **10,642+ IIT Kharagpur Previous Examination Question Papers (2000–2026)** with instant filtering by course code, department, and semester. | `HTML` `CSS` `JavaScript` `Search UI` | [Repo](https://github.com/praveenantemass123/IIT-Kgp-question-papers) |

---

### 3. Product Engineering, Case Studies & Creative Tech

| Project | Summary & Engineering Impact | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[ROUTE-WEAVER](https://github.com/praveenantemass123/ROUTE-WEAVER)** | Smart Indian Railways routing prototype discovering confirmed multi-leg connections to bypass waitlists using **Haversine elliptic corridor pruning** (`d₁ + d₂ ≤ 1.15·d`) and vector projection (`t ∈ [0.05, 0.95]`), paired with an interactive **PM Case Study**. | `JavaScript` `Tailwind` `Chart.js` `Geo-Routing` | [Repo](https://github.com/praveenantemass123/ROUTE-WEAVER) |
| **[Itemshare_case_study](https://github.com/praveenantemass123/Itemshare_case_study)** | Interactive Product Management case study dashboard for a hyper-local equipment-sharing network — covering user validation, **Recharts** TAM/growth projections, MoSCoW MVP scoping, GTM rollout, and A/B test hypotheses. | `React` `Vite` `Tailwind CSS` `Recharts` | [Repo](https://github.com/praveenantemass123/Itemshare_case_study) |
| **[IIT-Kgp-Rapido-Animation](https://github.com/praveenantemass123/IIT-Kgp-Rapido-Animation)** | **75-second HD (1,800 frames @ 24fps) Blender 4.5 EEVEE Next** 3D workflow simulation mapping Rapido bike-taxi operations across IIT Kharagpur, paired with an interactive Captain Driver UI. | `Python` `Blender 4.5` `EEVEE Next` `HTML/JS` | [Repo](https://github.com/praveenantemass123/IIT-Kgp-Rapido-Animation) |

<details>
<summary><strong>More Repositories (Web Apps &amp; Design)</strong></summary>

- **[Classic-Checkers](https://github.com/praveenantemass123/Classic-Checkers)** — Local multiplayer Checkers built from scratch in **React + Vite** (forced jumps, multi-jumps, king promotion, move history).
- **[sudoku](https://github.com/praveenantemass123/sudoku)** — Clean, responsive Sudoku web app in **Vanilla JavaScript** with 4 difficulty tiers (`Easy` to `Expert`) and dark/light theme toggle.
- **[My-portfolio](https://github.com/praveenantemass123/My-portfolio)** — Full-stack graphic design portfolio template (**HTML/CSS/JS** + **Node.js/Express** contact API).

</details>

---

## Technical Stack

<div align="center">

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**AI / ML & Scientific Computing**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_GenAI-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Systems, Backend & Web**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

</div>

---

## Let's Connect

I'm actively looking for opportunities in **AI / ML Engineering**, **Software & Distributed Systems**, and **Product Engineering**.

- **Email:** [praveenkumar1782o@gmail.com](mailto:praveenkumar1782o@gmail.com)
- **GitHub:** [@praveenantemass123](https://github.com/praveenantemass123)
- **Live Product Demo:** [Enterprise Semantic File Manager](https://enterprise-semantic-file-manager.vercel.app)
