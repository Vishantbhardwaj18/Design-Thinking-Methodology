<p align="center">
  <img src="assets/banner.svg" alt="Design Thinking & Methodology — Group 09: Designing Pedagogies for Every Learning Style" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-21DCS2MP-5E2A2F" alt="Course 21DCS2MP">
  <img src="https://img.shields.io/badge/Group-09-5E2A2F" alt="Group 09">
  <img src="https://img.shields.io/badge/Method-Design%20Thinking-8B4A4F" alt="Method: Design Thinking">
  <img src="https://img.shields.io/badge/Deliverable-Presentation%20(PPTX%20%2B%20PDF)-8B4A4F" alt="Deliverable: Presentation (PPTX + PDF)">
</p>

# Design Thinking & Methodology — Group 09

> **Topic:** Designing pedagogies in line with the different learning styles of students to provide an immersive learning experience.

This repository holds Group 09's project for **Design Thinking and Methodology (21DCS2MP)**. Using the design thinking process, the project studies how students with different learning preferences — **visual, auditory, kinesthetic, reading/writing and social** — experience the classroom, maps the people who shape that experience, and generates and ranks ideas for personalized, immersive and technology-enabled teaching.

📄 **[View the presentation (PDF)](presentation/Group-09-DTM-Presentation.pdf)** · 📥 **[Download the original (PPTX)](presentation/Group-09-DTM-Presentation.pptx)** · 🖼️ **[Slide gallery](docs/slide-gallery.md)**

---

## Table of contents

1. [Team](#-team)
2. [Process overview](#-process-overview)
3. [Problem statement](#1-problem-statement)
4. [Stakeholders](#2-stakeholders)
5. [Stakeholder map — power vs interest](#3-stakeholder-map--power-vs-interest)
6. [L0 architecture](#4-l0-architecture)
7. [Opportunity statement](#5-opportunity-statement)
8. [Ideation — divergence](#6-ideation--divergence)
9. [Convergence — top six ideas](#7-convergence--top-six-ideas)
10. [Personas](#8-personas)
11. [Journey map — Fatima](#9-journey-map--fatima)
12. [Three laws of design thinking](#10-three-laws-of-design-thinking)
13. [Repository structure](#-repository-structure)

---

## 👥 Team

| Name | Registration No. |
| --- | --- |
| **Vishant Bhardwaj** | RA2411056030173 |
| **Maanya Tyagi** | RA2411056030176 |

**Course:** Design Thinking and Methodology (21DCS2MP)  
**Submitted to:** Dr. Sanjeev Kumar

---

## 🧭 Process overview

The presentation moves through the **Empathize → Define → Ideate** stages of design thinking and closes with three design principles applied to teaching.

```mermaid
flowchart LR
    E["<b>Empathize</b><br/>Problem statement<br/>Stakeholders<br/>Personas<br/>Journey map"]
    D["<b>Define</b><br/>Power–interest map<br/>L0 architecture<br/>Opportunity statement"]
    I["<b>Ideate</b><br/>Divergence: 60 ideas<br/>Convergence: top 6"]
    P["<b>Principles</b><br/>Less is more<br/>2% = 200%<br/>Prioritization"]
    E --> D --> I --> P
```

| Section | Design thinking stage | Slides |
| --- | --- | --- |
| Topic & problem statement | Empathize | [2](assets/slides/slide-02.jpg), [3](assets/slides/slide-03.jpg) |
| Stakeholders & power–interest map | Empathize / Define | [4](assets/slides/slide-04.jpg), [5](assets/slides/slide-05.jpg), [6](assets/slides/slide-06.jpg) |
| L0 architecture | Define | [7](assets/slides/slide-07.jpg) |
| Opportunity statement | Define | [8](assets/slides/slide-08.jpg) |
| Ideas (divergence) | Ideate | [9](assets/slides/slide-09.jpg), [10](assets/slides/slide-10.jpg) |
| Convergence | Ideate | [11](assets/slides/slide-11.jpg) |
| Personas | Empathize | [12](assets/slides/slide-12.jpg), [13](assets/slides/slide-13.jpg), [14](assets/slides/slide-14.jpg) |
| Journey map | Empathize | [15](assets/slides/slide-15.jpg) |
| Three laws of design thinking | Principles | [16](assets/slides/slide-16.jpg), [17](assets/slides/slide-17.jpg), [18](assets/slides/slide-18.jpg) |

---

## 1. Problem statement

- Students have different learning styles — some learn best through visuals, others through listening, and some through hands-on activities.
- Traditional teaching methods often use the same approach for all learners, without considering these differences.
- This leads to reduced interest, lower motivation, and difficulty in understanding or remembering lessons.
- Many students feel disconnected and do not reach their full learning potential.
- There is a need to design **personalized and engaging teaching methods** that suit different learning styles.
- By doing this, we can create **immersive learning experiences** that improve student understanding, interest, and overall performance.

**Learning styles considered**

| Style | Learns best through |
| --- | --- |
| 👁️ Visual | Pictures, videos, diagrams, mind maps and models |
| 🎧 Auditory | Lectures, discussions, podcasts and narration |
| 🤸 Kinesthetic | Hands-on work, experiments, games and movement |
| 📝 Reading / Writing | Notes, reports, journals and reflective writing |
| 🤝 Social | Group discussion, peer teaching and collaboration (see the [Fatima persona](#persona-2-fatima--the-social-learner)) |

---

## 2. Stakeholders

| Stakeholder | Who they are |
| --- | --- |
| **Students** | The primary users, directly affected by the teaching methods and learning experience. |
| **Teachers / Educators** | Design and deliver the content; their teaching style and flexibility shape student learning. |
| **School / College Administrators** | Implement the curriculum and approve changes in teaching methods. |
| **Curriculum Designers** | Create the educational framework and learning materials used in classrooms. |
| **Parents / Guardians** | Support students at home and care about their academic progress and engagement. |
| **Policy Makers / Government Bodies** | Set guidelines, standards and policies for education systems. |

---

## 3. Stakeholder map — power vs interest

| Stakeholder | Power | Interest | Role / action needed |
| --- | :---: | :---: | --- |
| Teachers | High | High | Actively involve in co-creating pedagogy; key decision-makers. |
| Students | Low | High | End-users of the solution; need to be understood and prioritized. |
| Administrators | High | Medium | Support and approve implementation; manage resources. |
| Curriculum Designers | Medium | High | Support and approve implementation; manage resources. |
| Parents | Medium | Medium | Keep informed and engaged; support at home. |
| Policy Makers | High | Low | Set regulations; influence large-scale adoption. |

```mermaid
quadrantChart
    title Stakeholder power vs interest
    x-axis Low Interest --> High Interest
    y-axis Low Power --> High Power
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed
    Teachers: [0.85, 0.85]
    Administrators: [0.5, 0.85]
    Policy Makers: [0.15, 0.85]
    Curriculum Designers: [0.85, 0.42]
    Parents: [0.5, 0.42]
    Students: [0.85, 0.15]
```

<sub>Plotted from the table above: High near the edges, Medium near the centre lines, Low near the opposite edges. Quadrant labels follow the standard power–interest grid.</sub>

---

## 4. L0 architecture

**Personalized learning techniques for different students, across different planners:**

| Educational Planners | Curriculum Designers | Pedagogies (by learning style) | Infrastructure (for immersive learning) |
| --- | --- | --- | --- |
| **Find needs** — the different ways students learn | **Make content** — match lessons to learning styles | **Visual** — pictures, videos and models | **Digital tools** — learning apps and LMS |
| **Set goals** — create engaging learning | **Plan activities** — use many ways to learn | **Auditory** — lecture discussions, podcasts | **Technology & devices** — laptops, tablets, headsets |
| **Provide resources** — human, financial, tech | **Plan tests** — use different ways to check learning | **Kinesthetic** — hands-on, experiments, games | **Smart tools** — VR/AR, 3D printing, robotics |
| **Involve everyone** — teachers, parents and students | **Train teachers** — help them teach in new ways | **Reading/Writing** — notes, reports and journals | **Learning spaces** — labs, makerspaces, flexible rooms |
| **Make rules** — support new ways of teaching | **Review & improve** — use feedback to grow | **Mix methods** — combine online and real experiences | **Internet** — fast, stable connection |

---

## 5. Opportunity statement

| Opportunity | What it means | Example |
| --- | --- | --- |
| 🎨 **Personalized learning styles** | Tailor lessons for visual, auditory and kinesthetic learners. | Images for visual learners, discussions for auditory learners, hands-on tasks for kinesthetic learners. |
| 🕹️ **Immersive techniques** | Use simulations, VR and interactive tools to make learning active and fun. | Virtual tours of historical places or science labs. |
| 🎮 **Gamification** | Introduce quizzes and learning games to motivate students. | Apps that reward points for completing lessons. |
| 🤝 **Collaborative learning** | Encourage group work and peer teaching for deeper understanding. | Group projects and peer reviews. |
| 🧩 **Real-world problem solving** | Connect lessons to practical tasks students can relate to. | Business plans or science projects based on daily life. |
| 📊 **Personalized feedback** | Use technology to provide ongoing feedback and progress tracking. | Online platforms that suggest areas to improve. |

---

## 6. Ideation — divergence

Six contributors (columns **VB, MT, SS, SG, AP, AT** in the deck) each generated ten ideas — **60 ideas in total**, ranging from learning-focused concepts (adaptive learning modules, VR role-plays, teach-back circles, 360° virtual field trips) to wider campus and productivity tools.

➡️ **The full list of all 60 ideas is in [`docs/ideation-divergence.md`](docs/ideation-divergence.md).**

---

## 7. Convergence — top six ideas

The six shortlisted ideas were scored by every contributor using weighted votes of **1000g, 100g and 10g**, then totalled.

| Rank | Idea | VB | MT | SS | SG | AP | AT | **Total** |
| :---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ⭐ 1 | Smart tool that auto-generates README files and diagrams directly from code repositories | 1000g | 100g | 1000g | 1000g | 100g | 100g | **3300g** |
| 2 | App that maps local buses, tempos and e-rickshaws to simplify public transport in semi-urban areas | 100g | 100g | 1000g | 10g | 100g | 1000g | **2310g** |
| 3 | Augmented reality tool that visualizes computer science concepts like trees and OS processes in 3D | 10g | 1000g | 100g | 1000g | 10g | 100g | **2220g** |
| 4 | Short cinematic lectures that blend storytelling with academic content to boost engagement and retention | 1000g | 10g | 10g | 1000g | 100g | 10g | **2130g** |
| 5 | Virtual simulation labs where students can safely practice real-world decision-making scenarios | 10g | 100g | 10g | 100g | 1000g | 100g | **1320g** |
| 6 | AI tutor that explains coding errors by teaching the underlying concept, not just fixing the bug | 100g | 10g | 1000g | 10g | 100g | 10g | **1230g** |

⭐ The top-scoring idea (3300g) is highlighted on [slide 11](assets/slides/slide-11.jpg).

---

## 8. Personas

A **persona** is a simple, fictional profile representing a typical student's learning style, needs and challenges, used to design better teaching. Each persona is built from five elements: **background, challenges faced, motivation, doubts and fears, and aspiration**.

### Persona 1: Riya — the visual learner

| | |
| --- | --- |
| **Background** | 19-year-old undergraduate majoring in Graphic Design. Enjoys colors, patterns and spatial organization; often uses diagrams and mind maps to understand complex topics. |
| **Challenges faced** | Struggles to stay engaged during long lectures without visual aids. Finds it difficult to process large blocks of text and feels lost when concepts are explained only verbally. |
| **Motivation** | Visually stimulating materials that let her see the bigger picture and the relationships between concepts. |
| **Doubts & fears** | Fears missing important information in lectures because she can't visualize what's being explained; doubts her ability to grasp abstract ideas without visual support. |
| **Aspiration** | To develop her design skills deeply and become a creative professional who communicates ideas clearly through visual storytelling. |

### Persona 2: Fatima — the social learner

| | |
| --- | --- |
| **Background** | 20-year-old Psychology major who thrives in group discussions and collaborative learning environments; enjoys sharing ideas and learning from peers. |
| **Challenges faced** | Struggles with courses built on solitary reading or independent assignments; feels isolated when learning materials are not designed for interaction. |
| **Motivation** | Active participation and social engagement; learning feels more meaningful when connected to peer conversations. |
| **Doubts & fears** | Fears missing out on different perspectives when studying alone; doubts her understanding if she doesn't get to discuss concepts openly. |
| **Aspiration** | To work in community-based psychology roles where collaboration and communication are key. |

---

## 9. Journey map — Fatima

```mermaid
journey
    title Fatima's learning journey as a social learner
    section Anticipate
      Looks forward to group work: 5: Fatima
    section Enter
      Meets peers in first class: 4: Fatima
    section Engage
      Solo, theory-heavy essay: 3: Fatima
    section Exit
      Submits feeling unsure: 1: Fatima
    section Reflect
      Sees value of group learning: 3: Fatima
      Joins study groups and forums: 5: Fatima
```

| Stage | What happens | How she feels |
| --- | --- | --- |
| **Anticipate** | Reads the course introduction and schedule; looks forward to group projects and discussions. | 😊 Positive start — excited and motivated to begin her psychology course. |
| **Enter** | Joins the first class session, meets peers and contributes actively to group tasks. | 🙂 Still positive — enthusiastic, enjoys connecting with peers in early group activities. |
| **Engage** | Assigned an individual essay task with minimal peer contact; materials are theory-heavy with no discussion. | 😕 Slight dip — feels isolated with few collaboration opportunities. |
| **Exit** | Submits her assignment but feels unsure; notices peers scoring higher and questions her understanding. | 😔 Negative point — doubts her understanding after seeing peers perform better. |
| **Reflect** | Reflects on the experience, seeks study groups for future learning and joins an online community-based psychology forum. | 🙂 Rising again → 😊 positive end — realizes the importance of group learning and feedback, and makes learning meaningful again. |

<sub>Emotion scores in the diagram (1 = lowest, 5 = highest) follow the curve on [slide 15](assets/slides/slide-15.jpg).</sub>

---

## 10. Three laws of design thinking

| Law | Key idea | In practice | Impact |
| --- | --- | --- | --- |
| **1 — Less is more** | Simplicity enhances clarity and learning efficiency. | Concise pre-class materials (short videos, key notes, targeted quizzes); one learning objective per module; minimal but meaningful visuals; clarity over complexity. | Students focus better; learning feels lighter but deeper; encourages independent, confident learners. |
| **2 — 2% = 200%** | Small changes in design create massive learning impact. | Visual aids for visual learners; audio narration or podcasts for auditory learners; interactive activities for kinesthetic learners; short reflective writing for reading/writing learners. | A minor 2% tweak in design can lead to 200% growth in engagement and comprehension; promotes inclusivity and motivation across learning styles. |
| **3 — Prioritization** | Focus on the most impactful learning needs first to maximize effectiveness and inclusivity. | Identify critical learning goals for diverse learners; put time and resources into high-priority strategies; build foundations before complex topics; adjust priorities from student feedback and outcomes. | Better use of resources, higher student success and inclusive engagement — no learner is overlooked. |

---

## 📁 Repository structure

```
Design-Thinking-Methodology/
├── README.md                          ← project overview (this file)
├── presentation/
│   ├── Group-09-DTM-Presentation.pptx ← original presentation
│   └── Group-09-DTM-Presentation.pdf  ← PDF for viewing on GitHub
├── docs/
│   ├── ideation-divergence.md         ← all 60 ideas from the divergence round
│   └── slide-gallery.md               ← every slide as an image
└── assets/
    ├── banner.svg
    └── slides/                        ← slide-01.jpg … slide-19.jpg
```

## ▶️ How to view

- **On GitHub:** open [`presentation/Group-09-DTM-Presentation.pdf`](presentation/Group-09-DTM-Presentation.pdf) — GitHub previews it in the browser — or browse the [slide gallery](docs/slide-gallery.md).
- **Offline:** download [`Group-09-DTM-Presentation.pptx`](presentation/Group-09-DTM-Presentation.pptx) and open it in Microsoft PowerPoint, Google Slides or LibreOffice Impress.

---

<p align="center"><b>Group 09</b> · Vishant Bhardwaj & Maanya Tyagi · Design Thinking and Methodology (21DCS2MP)</p>
