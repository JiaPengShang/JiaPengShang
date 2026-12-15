# Hi, I'm Jiapeng Shang

Master's student in Software Engineering at **Dalian University of Technology**, with bachelor's degrees in Internet of Things Engineering and Computer Science.

I build software end to end, from sensors on a Raspberry Pi to serverless cloud back ends, desktop games and watch apps, and then I test it until it breaks. Lately that means fuzzing distributed databases: three bugs I reported to [rqlite](https://github.com/rqlite/rqlite) have been fixed by its maintainers.

## Education

| Institution | Degree | Years |
|---|---|---|
| **Dalian University of Technology**, China | Master's in Software Engineering (in progress) | 2026 – present |
| **Massey University**, New Zealand | Bachelor of Information Sciences, majoring in Computer Science | 2025 – 2026 |
| **Hebei University of Technology**, China | Bachelor of Engineering in Internet of Things Engineering<br>GPA 3.82 / 4.0, ranked 1st of 94 | 2022 – 2026 |

## Highlights

- **Upstream bug fixes:** my fuzzer found bugs in rqlite v10.9.0. I reported three, and all three were fixed in v10.10: [rqlite#3131](https://github.com/rqlite/rqlite/issues/3131), [rqlite#3135](https://github.com/rqlite/rqlite/issues/3135), [rqlite#3142](https://github.com/rqlite/rqlite/issues/3142).
- **China National Scholarship**, 2024–2025.
- **National second prize, China International College Students' Innovation Competition.** I led the team that built a Unity VR game about Chinese shadow-puppet theatre.
- **National second prize, National College Students' Digital Media Technology Works and Creativity Competition.** The project was a management system for an elderly-care community, now a registered software copyright.
- **More than 10 national-level awards** in programming, algorithm, data analysis and AI competitions.

## Featured projects

| Project | What it does | Built with |
|---|---|---|
| [**rqlite-fuzz**](https://github.com/JiaPengShang/rqlite-fuzz) | Differential fuzzer for the rqlite distributed database, with fault injection and coverage guidance. It covered 2.1× as much of rqlite's Go code as a SQLancer baseline and found 10 bugs. | Python, Raft, SQLite |
| [**smart-greenhouse-iot**](https://github.com/JiaPengShang/smart-greenhouse-iot) | Serverless platform that monitors and controls a greenhouse from a Raspberry Pi. | TypeScript, AWS IoT Core, Lambda, DynamoDB, Cognito, CDK, React |
| [**JockeyAI**](https://github.com/JiaPengShang/JockeyAI) | Nutrition analysis for professional jockeys. It reads food diaries and meal photos, classifies foods and compares intake with daily targets. | Python, OpenAI API, scikit-learn, Streamlit |
| [**slap-bass-rhythm-game**](https://github.com/JiaPengShang/slap-bass-rhythm-game) | Rhythm-driven grid combat game on a custom Swing engine, with A*, BFS and greedy best-first enemy AI. | Java |
| [**timetagger-wear-os**](https://github.com/JiaPengShang/timetagger-wear-os) | Voice-first time tracking for smartwatches, with a Tile and a companion watch face. | Kotlin, Jetpack Compose, Wear OS |
| [**ipv6-ftp-server**](https://github.com/JiaPengShang/ipv6-ftp-server) | Cross-platform FTP server (RFC 959 and RFC 2428) with IPv6 dual-stack support and end-to-end tests. | C++, sockets |

**More projects**

- **Games:** [goaliebot-soccer](https://github.com/JiaPengShang/goaliebot-soccer), physics-driven robot soccer in Unity against a predictive AI goalkeeper.
- **Systems:** [buddy-memory-allocator](https://github.com/JiaPengShang/buddy-memory-allocator), a buddy-system `malloc`/`free` in C++ with unit tests and a benchmark.
- **IoT:** [Smart-Environment-Monitoring-System](https://github.com/JiaPengShang/Smart-Environment-Monitoring-System-Raspberry-Pi-IoT-Project), a Raspberry Pi environment monitor with a Flask dashboard and alerts.
- **Web:** [personality-profiler](https://github.com/JiaPengShang/personality-profiler), a FastAPI Big Five questionnaire with career and movie recommendations.
- **AI:**
  - [8puzzle-astar-uc](https://github.com/JiaPengShang/8puzzle-astar-uc), A* and uniform-cost search for the 8-puzzle.
  - [fuzzy-inverted-pendulum](https://github.com/JiaPengShang/fuzzy-inverted-pendulum), a fuzzy-logic controller that balances an inverted pendulum.

## Tech stack

| Area | Tools |
|---|---|
| Languages | Python, C++, Java, Kotlin, TypeScript, C#, C |
| Back end and cloud | FastAPI, Flask, Spring Boot, AWS (IoT Core, Lambda, DynamoDB, Cognito, CDK), Docker |
| Front end and apps | React, Streamlit, Jetpack Compose, Wear OS, Java Swing, Unity |
| Data and AI | scikit-learn, OpenAI API, pandas, Plotly, heuristic search, fuzzy logic |
| Testing and systems | Fuzzing, differential testing, fault injection, Raft, SQLite, socket programming |

## Publications

Both papers are in Chinese, and I am first author on each.

- **Load balancing for IoT links with an improved particle swarm optimisation algorithm.** *Computer Programming Skills & Maintenance*, 2025.
- **Smart logistics supply-chain management based on IoT technology.** *Engineering Technology and Management*, 2025.

## Languages

- Chinese: native.
- English: IELTS 7.0.
