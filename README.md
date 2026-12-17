<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:8957e5&height=200&section=header&text=Gustavo%20Toneli&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Software%20Engineer%20%C2%B7%20AI%20Engineer%20%40%20Tess%20AI&descAlignY=58&descSize=18&animation=fadeIn" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=760&lines=Construo+o+roteador+de+modelos+da+Tess+AI+%F0%9F%A7%AD;LLM+routing+%C2%B7+prompt+caching+%C2%B7+evals+%C2%B7+RAG;Impacto+primeiro%3A+custo%2C+lat%C3%AAncia+e+acerto+medidos;Laravel+%C2%B7+Python+%C2%B7+TypeScript+%C2%B7+Rust" alt="Typing SVG" />

<p>
  <a href="https://www.linkedin.com/in/gustavo-toneli-de-oliveira-b46756228"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:gustavo.toneli@outlook.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://tess.im"><img src="https://img.shields.io/badge/Tess%20AI-8957e5?style=for-the-badge&logo=openai&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=G59-Toneli&style=for-the-badge&color=1f6feb&label=VISITAS" />
</p>

</div>

---

## 🧠 Quem sou

Engenheiro de software na **[Tess AI](https://tess.im)**, plataforma brasileira de IA generativa com dezenas de modelos num lugar só.
Trabalho na camada que decide **qual modelo responde cada mensagem**, quanto isso custa e quão rápido chega ao usuário.

Meu jeito de trabalhar cabe em duas perguntas: **isso move o produto?** e **consigo provar com número?**

```ts
const toneli = {
  role: "Software Engineer · AI Engineer",
  company: "Tess AI",
  focus: ["LLM routing", "prompt caching", "evals & gold sets", "RAG", "latência de upload"],
  stack: ["Laravel/PHP", "Python", "TypeScript/React", "MySQL", "Postgres", "LiteLLM", "Docker"],
  mindset: "impacto medido > card fechado",
  goal: "arquiteto de software e engenheiro de IA",
};
```

---

## 🚀 O que estou construindo agora

<table>
<tr>
<td width="50%" valign="top">

### 🧭 Tess Router
Roteador **Auto** que escolhe o modelo por mensagem.

- Classificador (Jev) define **dificuldade × domínio** da tarefa
- Matriz **modo × domínio × faixa** (Economia, Equilíbrio, Inteligência)
- **Custo de troca** com cache real: só troca de modelo se compensar
- **Router personalizado**: o usuário monta o próprio, com o retorno estimado
- Rotação de modelos por célula, pesada pelos **votos** dos usuários
- Gold set + aba **Eval** no admin a cada versão do classificador
- Chip no chat mostra **qual modelo respondeu e por quê**

</td>
<td width="50%" valign="top">

### ⚡ Upload de anexos mais rápido
Do clipe ao "pode perguntar" no menor tempo.

- Medição por etapa do upload em produção (spans por estágio)
- OCR de PDF em **pipeline e em paralelo** no Google Vision
- Embedding em rajada dentro do orçamento de tokens/min
- Envio liberado assim que o anexo fica pronto (sem espera fixa)
- Upload assíncrono: responde antes do fim do processamento

### 📂 Agentic File Navigation
- Contexto **append-only** pra prompt cache valer no Agent Mode
- Observabilidade de cache hit, custo e créditos antes × depois

</td>
</tr>
</table>

---

## 📊 Na Tess, em números

<div align="center">

| 🔀 PRs mergeados | 📅 Desde | 🗂️ Cards entregues | 🏗️ Repo principal |
| :---: | :---: | :---: | :---: |
| **200+** | out/2026 | **100+** | `tess-mono-repo` (monorepo) |

</div>

> A maior parte do meu trabalho vive em repositórios privados. Os gráficos abaixo mostram só a parte pública.

---

## 🛠️ Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=php,laravel,python,fastapi,ts,react,nextjs,nodejs,rust&perline=9" /><br/>
<img src="https://skillicons.dev/icons?i=mysql,postgres,redis,docker,gcp,aws,githubactions,linux,vscode&perline=9" />

</div>

| Área | O que uso |
| --- | --- |
| 🤖 IA / LLM | Roteamento de modelos, LiteLLM, Claude, GPT, Gemini, prompt caching, RAG, embeddings, OCR, evals com gold set, LLM-as-judge |
| ⚙️ Backend | Laravel/PHP, Python (FastAPI), Node.js, filas e jobs, feature toggles |
| 🎨 Frontend | React, TypeScript, Next.js, Tailwind |
| 🗄️ Dados | MySQL, PostgreSQL, Redis, pgvector |
| 🔭 Observabilidade | Sentry, OpenTelemetry, PostHog, dashboards de KPI |
| 🧰 Workflow | Docker, GitHub Actions, Linear, Claude Code com skills próprias |

---

## 🧪 Projetos públicos

<div align="center">

<a href="https://github.com/G59-Toneli/agent-harness"><img src="https://github-readme-stats.vercel.app/api/pin/?username=G59-Toneli&repo=agent-harness&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/G59-Toneli/dataset-eval-skill"><img src="https://github-readme-stats.vercel.app/api/pin/?username=G59-Toneli&repo=dataset-eval-skill&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/G59-Toneli/rag-engineering-skill"><img src="https://github-readme-stats.vercel.app/api/pin/?username=G59-Toneli&repo=rag-engineering-skill&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/G59-Toneli/loop-test-skill"><img src="https://github-readme-stats.vercel.app/api/pin/?username=G59-Toneli&repo=loop-test-skill&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/G59-Toneli/tasks"><img src="https://github-readme-stats.vercel.app/api/pin/?username=G59-Toneli&repo=tasks&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/G59-Toneli/GIToneli"><img src="https://github-readme-stats.vercel.app/api/pin/?username=G59-Toneli&repo=GIToneli&theme=tokyonight&hide_border=true" /></a>

</div>

---

## 📈 GitHub

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=G59-Toneli&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=G59-Toneli&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />

<img src="https://streak-stats.demolab.com?user=G59-Toneli&theme=tokyonight&hide_border=true" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=G59-Toneli&theme=tokyo-night&hide_border=true&area=true" width="100%" />

</div>

---

<div align="center">

<sub>🐸 Código qualquer um gera com IA. O diferencial é acertar o ponto que move o produto.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8957e5,50:1f6feb,100:0d1117&height=120&section=footer" width="100%" />

</div>
