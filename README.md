<!--
  ================================================================
  GITHUB PROFILE README: SETUP (delete this comment block after editing)
  ================================================================
  Find-and-replace these placeholders before publishing:

    YOUR_GITHUB_USERNAME  ->  exact GitHub username (used by every stats widget)
    YOUR_NAME             ->  display name (in the banner URLs, write spaces as %20, e.g. Jane%20Doe)
    YOUR_LINKEDIN_ID      ->  the part after linkedin.com/in/
    YOUR_EMAIL            ->  email address
    YOUR_PORTFOLIO_URL    ->  full portfolio URL incl. https://  (delete the badge if none)
    REPO_NAME_1..4        ->  real public repository names (Featured Projects section)

  This file must be README.md in a PUBLIC repo named exactly like the username
  (github.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME) to show on the profile.
  ================================================================
-->

<!-- ============================== HERO ============================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:1E1B4B,100:6D28D9&height=210&section=header&text=Rahul-Raj&fontSize=46&fontColor=FFFFFF&fontAlignY=36&desc=Python%20Full-Stack%20%7C%20Generative%20AI%20%7C%20LLM%20Engineering&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="rahul: Python Full-Stack Developer, Generative AI and LLM Engineering" />
</p>

<h3 align="center">Python Full-Stack Developer | Generative AI | LLM Engineering | Backend &amp; Distributed Systems</h3>

<p align="center">
  <a href="https://github.com/YOUR_GITHUB_USERNAME">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=560&height=40&lines=Python+Full-Stack+Developer;Generative+AI+Enthusiast;LLM+Engineering;RAG+%26+AI+Applications;Backend+Developer;Distributed+Systems+Enthusiast;Java+Backend+Developer" alt="Python Full-Stack Developer · Generative AI Enthusiast · LLM Engineering · RAG &amp; AI Applications · Backend Developer · Distributed Systems Enthusiast · Java Backend Developer" />
  </a>
</p>

<p align="center">
  <em>Building scalable backend systems and intelligent applications with Python, Django, Generative AI, RAG, and modern cloud technologies.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Software_Engineer-MountBlue_Technologies-6D28D9?style=flat-square&labelColor=161B22" alt="Software Engineer at MountBlue Technologies" />
  <img src="https://img.shields.io/badge/Location-Bengaluru,_India-6D28D9?style=flat-square&labelColor=161B22" alt="Bengaluru, India" />
  <img src="https://img.shields.io/badge/Focus-Python_·_Django_·_GenAI-6D28D9?style=flat-square&labelColor=161B22" alt="Focus: Python, Django, Generative AI" />
</p>

<br/>

## About Me

I'm a **Software Engineer at MountBlue Technologies Private Limited, Bengaluru**, where I build full-stack applications with **Python, Django and Django REST Framework**.

- **Primary direction:** Python full-stack development, moving into **Generative AI and LLM engineering**: RAG architectures, LLM integration, parameter-efficient fine-tuning (**LoRA / QLoRA**), **MCP (Model Context Protocol)** and **AI agents** with tool-calling workflows.
- **Java foundation:** 8 months of Java backend training at **JSpiders**: Core Java, **Spring Boot**, Spring MVC, Spring Security, **Hibernate** and JDBC.
- **Distributed systems and cloud:** message-driven design with **Apache Kafka** and **RabbitMQ**; containerised deployment with **Docker**, **Kubernetes** and **AWS**.
- **Data:** NumPy and Pandas for analysis; **PySpark** and **Apache Airflow** for pipelines.
- **Full-stack and open source:** React.js and Node.js from my work at Main Flow Services and Technologies; contributor to **GirlScript Summer of Code**.

<br/>

## Generative AI &amp; LLM Engineering

<p align="center">
  <img src="https://img.shields.io/badge/Generative_AI-6D28D9?style=for-the-badge" alt="Generative AI" />
  <img src="https://img.shields.io/badge/LLMs-6D28D9?style=for-the-badge" alt="LLMs" />
  <img src="https://img.shields.io/badge/RAG-6D28D9?style=for-the-badge" alt="RAG" />
  <img src="https://img.shields.io/badge/LoRA-6D28D9?style=for-the-badge" alt="LoRA" />
  <img src="https://img.shields.io/badge/QLoRA-6D28D9?style=for-the-badge" alt="QLoRA" />
  <img src="https://img.shields.io/badge/MCP-6D28D9?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/AI_Agents-6D28D9?style=for-the-badge" alt="AI Agents" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>01 · Large Language Models</h4>
      <ul>
        <li>LLM application development</li>
        <li>Prompt engineering</li>
        <li>Context engineering</li>
        <li>Model integration into Python backends</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>02 · Retrieval-Augmented Generation</h4>
      <ul>
        <li>Document-based question answering</li>
        <li>Knowledge retrieval with embeddings</li>
        <li>Semantic search and vector database concepts</li>
        <li>Context-aware LLM responses grounded in source data</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>03 · Fine-Tuning &amp; Optimization</h4>
      <ul>
        <li>LLM fine-tuning with <b>PEFT</b></li>
        <li><b>LoRA</b>: trains small low-rank adapter matrices while the base weights stay frozen</li>
        <li><b>QLoRA</b>: applies LoRA on a 4-bit quantized base model to cut GPU memory further</li>
        <li>Model quantization</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>04 · AI Agents &amp; MCP</h4>
      <ul>
        <li>AI agents and tool calling</li>
        <li><b>MCP</b> for connecting LLMs to external tools and data</li>
        <li>Intelligent, multi-step workflows</li>
        <li>AI application architecture</li>
      </ul>
    </td>
  </tr>
</table>

**How these pieces fit together** (the reference architecture I design around):

```mermaid
flowchart LR
    U([User]) --> B["Python Backend<br/>Django · DRF"]
    B --> A{"RAG / AI Agent"}
    A -- "retrieve context" --> V[("Vector DB<br/>Embeddings")]
    A --> L["LLM"]
    L -- "tool calls" --> T["Tools / MCP Servers"]
    T -- "results" --> L
    L --> R([Response])
```

<br/>

## Tech Arsenal

<table>
  <tr>
    <td width="26%"><b>Languages</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=py,java,js,html,css&theme=dark" alt="Python, Java, JavaScript, HTML5, CSS3" /><br/>
      <sub>Python · Java · JavaScript · SQL · HTML5 · CSS3</sub>
    </td>
  </tr>
  <tr>
    <td><b>Python Backend &amp; Full-Stack</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=py,django&theme=dark" alt="Python, Django" /><br/>
      <img src="https://img.shields.io/badge/Django_REST_Framework-161B22?style=flat-square&logo=django&logoColor=44B78B" alt="Django REST Framework" />
      <img src="https://img.shields.io/badge/Socket.IO-161B22?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
      <img src="https://img.shields.io/badge/WebRTC-161B22?style=flat-square&logo=webrtc&logoColor=white" alt="WebRTC" /><br/>
      <sub>REST APIs · Microservices · Authentication &amp; Authorization · API Integration</sub>
    </td>
  </tr>
  <tr>
    <td><b>Generative AI &amp; LLMs</b></td>
    <td>
      <sub><b>LLM Apps:</b> Generative AI · LLMs · Prompt Engineering · Context Engineering</sub><br/>
      <sub><b>RAG &amp; Retrieval:</b> RAG · Embeddings · Vector Databases · Semantic Search</sub><br/>
      <sub><b>Fine-Tuning:</b> LoRA · QLoRA · PEFT · Model Fine-Tuning · Quantization</sub><br/>
      <sub><b>Agents &amp; Integration:</b> AI Agents · MCP · Tool Calling · AI Application Integration</sub>
    </td>
  </tr>
  <tr>
    <td><b>Java Backend</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=java,spring,mysql&theme=dark" alt="Java, Spring, MySQL" /><br/>
      <img src="https://img.shields.io/badge/Spring_Boot-161B22?style=flat-square&logo=springboot&logoColor=6DB33F" alt="Spring Boot" />
      <img src="https://img.shields.io/badge/Spring_Security-161B22?style=flat-square&logo=springsecurity&logoColor=6DB33F" alt="Spring Security" />
      <img src="https://img.shields.io/badge/Hibernate-161B22?style=flat-square&logo=hibernate&logoColor=BCAE79" alt="Hibernate" /><br/>
      <sub>Core Java · OOP · Collections · Data Structures · Spring MVC · Spring Data · JDBC · Servlets</sub>
    </td>
  </tr>
  <tr>
    <td><b>Messaging &amp; Distributed Systems</b></td>
    <td>
      <img src="https://img.shields.io/badge/Apache_Kafka-161B22?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
      <img src="https://img.shields.io/badge/RabbitMQ-161B22?style=flat-square&logo=rabbitmq&logoColor=FF6600" alt="RabbitMQ" /><br/>
      <sub>Message Queues · Event-Driven Architecture · Async Communication · Microservices Communication</sub>
    </td>
  </tr>
  <tr>
    <td><b>Cloud &amp; DevOps</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,linux&theme=dark" alt="Docker, Kubernetes, AWS, Linux" /><br/>
      <sub>Containerization · Application Deployment · Infrastructure Management</sub>
    </td>
  </tr>
  <tr>
    <td><b>Data Engineering</b></td>
    <td>
      <img src="https://img.shields.io/badge/NumPy-161B22?style=flat-square&logo=numpy&logoColor=4DABCF" alt="NumPy" />
      <img src="https://img.shields.io/badge/Pandas-161B22?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
      <img src="https://img.shields.io/badge/PySpark-161B22?style=flat-square&logo=apachespark&logoColor=E25A1C" alt="PySpark" />
      <img src="https://img.shields.io/badge/Apache_Airflow-161B22?style=flat-square&logo=apacheairflow&logoColor=017CEE" alt="Apache Airflow" /><br/>
      <sub>Data Analysis · Data Processing · Data Pipelines · Big Data Processing</sub>
    </td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=react,nodejs,tailwind,html,css&theme=dark" alt="React, Node.js, Tailwind CSS, HTML5, CSS3" /><br/>
      <sub>React.js · Node.js · Tailwind CSS · MERN Stack</sub>
    </td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb&theme=dark" alt="PostgreSQL, MySQL, MongoDB" /><br/>
      <sub>SQL · Database Design · DBMS</sub>
    </td>
  </tr>
  <tr>
    <td><b>Developer Tools</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=git,github,postman&theme=dark" alt="Git, GitHub, Postman" /><br/>
      <sub>API Testing · SDLC · Operating Systems · Open-Source Development</sub>
    </td>
  </tr>
</table>

<br/>

## Experience

> ### Software Engineer · MountBlue Technologies Private Limited
> <sub>Bengaluru, India · <b>Current</b></sub>
>
> Python full-stack development: backend services and REST APIs with Django and Django REST Framework, plus the web front end.
>
> <img src="https://skillicons.dev/icons?i=py,django,html,css,js&theme=dark&perline=10" height="36" alt="Python, Django, HTML5, CSS3, JavaScript" /> &nbsp;<sub>· DRF · Cloud Technologies</sub>

> ### Java Backend Engineering Trainee · JSpiders Training &amp; Development Center
> <sub>8 months</sub>
>
> Built my backend engineering foundation in the Java ecosystem: object-oriented design, data structures, persistence and secure Spring applications.
>
> <img src="https://skillicons.dev/icons?i=java,spring,mysql&theme=dark&perline=10" height="36" alt="Java, Spring, MySQL" /> &nbsp;<sub>· Spring Boot · Spring MVC · Spring Security · Hibernate · JDBC · Servlets · OOP · DSA</sub>

> ### Full-Stack Developer · Main Flow Services and Technologies Pvt. Ltd.
>
> Full-stack web development with React.js on the front end and Node.js on the back end.
>
> <img src="https://skillicons.dev/icons?i=react,nodejs,js&theme=dark&perline=10" height="36" alt="React, Node.js, JavaScript" />

> ### Open-Source Contributor · GirlScript Summer of Code
>
> Contributed to open-source projects through GirlScript Summer of Code: GitHub collaboration, pull-request reviews and community-driven development.
>
> <img src="https://skillicons.dev/icons?i=git,github&theme=dark&perline=10" height="36" alt="Git, GitHub" />

<br/>

<!--
## Featured Projects

<!--
  PLACEHOLDER SECTION: fill in with REAL public repositories only.
  For each project: replace REPO_NAME_n, then edit the four lines under the card.
  Only mention RAG / LoRA / QLoRA / MCP if that repo's code or docs actually implement it.
  Delete any unused project block.
-->

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME_1"><img src="https://github-readme-stats.vercel.app/api/pin/?username=YOUR_GITHUB_USERNAME&repo=REPO_NAME_1&theme=tokyonight&hide_border=true&bg_color=0D1117" width="100%" alt="REPO_NAME_1" /></a>
      <sub><b>What it does:</b> [main functionality]<br/>
      <b>Problem solved:</b> [problem it solves]<br/>
      <b>Stack:</b> [e.g. Python · Django · DRF · PostgreSQL]</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME_2"><img src="https://github-readme-stats.vercel.app/api/pin/?username=YOUR_GITHUB_USERNAME&repo=REPO_NAME_2&theme=tokyonight&hide_border=true&bg_color=0D1117" width="100%" alt="REPO_NAME_2" /></a>
      <sub><b>What it does:</b> [main functionality]<br/>
      <b>Problem solved:</b> [problem it solves]<br/>
      <b>Stack:</b> [technologies]</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME_3"><img src="https://github-readme-stats.vercel.app/api/pin/?username=YOUR_GITHUB_USERNAME&repo=REPO_NAME_3&theme=tokyonight&hide_border=true&bg_color=0D1117" width="100%" alt="REPO_NAME_3" /></a>
      <sub><b>What it does:</b> [main functionality]<br/>
      <b>Problem solved:</b> [problem it solves]<br/>
      <b>Stack:</b> [technologies]</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME_4"><img src="https://github-readme-stats.vercel.app/api/pin/?username=YOUR_GITHUB_USERNAME&repo=REPO_NAME_4&theme=tokyonight&hide_border=true&bg_color=0D1117" width="100%" alt="REPO_NAME_4" /></a>
      <sub><b>What it does:</b> [main functionality]<br/>
      <b>Problem solved:</b> [problem it solves]<br/>
      <b>Stack:</b> [technologies]</sub>
    </td>
  </tr>
</table>

<br/>

-->
## Currently Exploring &amp; Building

<table>
  <tr>
    <td width="50%" valign="top">
      <b>AI &amp; LLMs</b>
      <ul>
        <li>Generative AI application development</li>
        <li>LLM application architecture</li>
        <li>Retrieval-Augmented Generation</li>
        <li>LLM fine-tuning with LoRA and QLoRA</li>
        <li>MCP-based AI integrations</li>
        <li>AI agents and tool-calling workflows</li>
        <li>Vector databases and semantic retrieval</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <b>Backend, Systems &amp; Data</b>
      <ul>
        <li>Advanced Python backend development</li>
        <li>Scalable Django REST APIs</li>
        <li>Distributed systems with Kafka and RabbitMQ</li>
        <li>Cloud-native application deployment</li>
        <li>Data engineering with PySpark and Airflow</li>
      </ul>
    </td>
  </tr>
</table>

<br/>

## Connect With Me

<p align="center">
  <a href="https://github.com/RAHUL-CB25"><img src="https://img.shields.io/badge/GitHub-161B22?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/rahul-raj-636693263/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:rahulcb.net@gmail.com"><img src="https://img.shields.io/badge/Email-6D28D9?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="YOUR_PORTFOLIO_URL"><img src="https://img.shields.io/badge/Portfolio-161B22?style=for-the-badge&logo=googlechrome&logoColor=A78BFA" alt="Portfolio" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6D28D9,45:1E1B4B,100:0D1117&height=110&section=footer" width="100%" alt="" />
</p>
