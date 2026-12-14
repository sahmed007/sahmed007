
## Hi there, I'm Samad 👋🏽

I have always enjoyed the early stages of building something, when there is little more than an idea and a handful of possibilities. I tend to favor tools that offer little friction between having an idea and morphing it into a tangible form.

Much of what interests me today lies closer to the hardware. I have been spending more time with embedded systems, robotics, and low-level programming, largely out of a desire to understand how things work beyond the abstractions I have spent my career working with.

<h4><ins>What I Do Best</ins></h4>

I work best when there is no established playbook. Give me a difficult problem, a set of constraints, and the freedom to figure out what needs to exist. I enjoy finding structure in ambiguity and carrying an idea from its earliest, messiest form to something that actually works.

Much of my curiosity manifests through building. I love bootstrapping tiny experiments quickly, pulling apart unfamiliar systems, and following a technical rabbit hole until I understand the machinery underneath. 

Not every experiment needs to become a product. Sometimes the understanding itself is the outcome.

<h4><ins>In Development</ins></h4>

<!-- ACTIVE-PROJECTS:START -->

<p>
  <a href="https://github.com/sahmed007/spotrs"><b>spotrs</b></a><br>
  A standalone Spotify remote built with Rust on ESP32<br>
  <sub><img src="https://img.shields.io/static/v1?label=&amp;message=%E2%80%8B&amp;color=rgba%280%2C0%2C0%2C0%29&amp;labelColor=rgba%280%2C0%2C0%2C0%29&amp;style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNCIgaGVpZ2h0PSIxNCIgdmlld0JveD0iMCAwIDE0IDE0Ij48Y2lyY2xlIGN4PSI3IiBjeT0iNyIgcj0iNSIgZmlsbD0iI2RlYTU4NCIvPjwvc3ZnPg%3D%3D" height="14" alt="" /> Rust &middot; Updated Dec 14, 2026</sub>
</p>

<p>
  <a href="https://github.com/sahmed007/pid"><b>pid</b></a><br>
  Interactive PID temperature-control simulator built in Rust with egui<br>
  <sub><img src="https://img.shields.io/static/v1?label=&amp;message=%E2%80%8B&amp;color=rgba%280%2C0%2C0%2C0%29&amp;labelColor=rgba%280%2C0%2C0%2C0%29&amp;style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNCIgaGVpZ2h0PSIxNCIgdmlld0JveD0iMCAwIDE0IDE0Ij48Y2lyY2xlIGN4PSI3IiBjeT0iNyIgcj0iNSIgZmlsbD0iI2RlYTU4NCIvPjwvc3ZnPg%3D%3D" height="14" alt="" /> Rust &middot; Updated Dec 05, 2026</sub>
</p>

<p>
  <a href="https://github.com/sahmed007/rook"><b>rook</b></a><br>
  A lightweight process runner and supervisor written in C<br>
  <sub><img src="https://img.shields.io/static/v1?label=&amp;message=%E2%80%8B&amp;color=rgba%280%2C0%2C0%2C0%29&amp;labelColor=rgba%280%2C0%2C0%2C0%29&amp;style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNCIgaGVpZ2h0PSIxNCIgdmlld0JveD0iMCAwIDE0IDE0Ij48Y2lyY2xlIGN4PSI3IiBjeT0iNyIgcj0iNSIgZmlsbD0iIzU1NTU1NSIvPjwvc3ZnPg%3D%3D" height="14" alt="" /> C &middot; Updated Nov 20, 2026</sub>
</p>

<!-- ACTIVE-PROJECTS:END -->

<sub><i>Automatically updated from public repository activity.</i></sub>

<h4><ins>Engineering Log</ins></h4>

<!-- ENGINEERING-LOG:START -->

<sub>2026 / WEEK 51 — Updated December 14, 2026</sub>

- Built the Spotify API client flow for PKCE authentication, scheduled token renewal and refresh-token rotation, playback and playlist requests, and rate-limit cooldown handling. — [spotrs](https://github.com/sahmed007/spotrs)
- Moved networking into a dedicated worker thread and routed button commands and volume updates through it. Added request timeouts, bounded response reads, and failure reporting. — [spotrs](https://github.com/sahmed007/spotrs)
- Added SH1106 OLED playback, playlist, and settings screens, along with debounced button navigation and potentiometer input. Capped display refreshes and skipped unchanged frames. — [spotrs](https://github.com/sahmed007/spotrs)
- Connected the hardware controls to Spotify playback commands and playlist selection, and added playback polling with track and artist display and clearer handling for inactive playback. — [spotrs](https://github.com/sahmed007/spotrs)
- Addressed ESP32 task stability by preventing main-task stack overflow and watchdog starvation, and added bounded Wi-Fi reconnection with backoff. — [spotrs](https://github.com/sahmed007/spotrs)

<!-- ENGINEERING-LOG:END -->

<sub><i>Automatically synthesized from the past seven days of public repository activity.</i></sub>

<h4><ins>Recent Writing</ins></h4>

<!-- BLOG-POST-LIST:START -->
- [Building a PID Controller in Rust](https://samadahmed.com/articles/building-a-pid-controller-in-rust)
- [Human in the Loop Is a Coping Mechanism](https://samadahmed.com/articles/human-in-the-loop)
- [Exploring Oil and Gas Wells in Texas](https://samadahmed.com/articles/inside-texas-wells-explorer)
- [How Do Agents Actually Work?](https://samadahmed.com/articles/how-do-agents-actually-work)
- [Analyzing Oil and Gas Production Growth](https://samadahmed.com/articles/analyzing-oil-gas-production)<!-- BLOG-POST-LIST:END -->

<h4><ins>Current Direction</ins></h4>

| discipline | areas of exploration |
| :--- | :--- |
| embedded systems | Bare-metal firmware, microcontrollers, peripheral drivers, RTOS |
| robotics | Kinematics, dynamics, controls, motion planning, perception, autonomy |
| systems programming | Memory, concurrency, networking, OS internals, performance |

<h4><ins>Tech Stack</ins></h4>

<table>
  <tr>
    <td><b>languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Rust-181818?style=flat-square&logo=rust&logoColor=F74C00" />
      <img src="https://img.shields.io/badge/Ruby-181818?style=flat-square&logo=ruby&logoColor=CC342D" />
      <img src="https://img.shields.io/badge/Python-181818?style=flat-square&logo=python&logoColor=FFD343" />
      <img src="https://img.shields.io/badge/C-181818?style=flat-square&logo=c&logoColor=A8B9CC" />
      <img src="https://img.shields.io/badge/C%2B%2B-181818?style=flat-square&logo=cplusplus&logoColor=659AD2" />
      <img src="https://img.shields.io/badge/TypeScript-181818?style=flat-square&logo=typescript&logoColor=3178C6" />
    </td>
  </tr>
  <tr>
    <td><b>hardware</b></td>
    <td>
      <img src="https://img.shields.io/badge/STM32-181818?style=flat-square&logo=stmicroelectronics&logoColor=4D9DE0" />
      <img src="https://img.shields.io/badge/ESP32-181818?style=flat-square&logo=espressif&logoColor=E7352C" />
      <img src="https://img.shields.io/badge/Nordic-181818?style=flat-square&logo=nordicsemiconductor&logoColor=00A9CE" />
      <img src="https://img.shields.io/badge/ARM-181818?style=flat-square&logo=arm&logoColor=0091BD" />
      <img src="https://img.shields.io/badge/Raspberry_Pi-181818?style=flat-square&logo=raspberrypi&logoColor=A22846" />
      <img src="https://img.shields.io/badge/FreeRTOS-181818?style=flat-square" />
    </td>
  </tr>
  <tr>
    <td><b>robotics</b></td>
    <td>
      <img src="https://img.shields.io/badge/ROS_2-181818?style=flat-square&logo=ros&logoColor=white" />
      <img src="https://img.shields.io/badge/OpenCV-181818?style=flat-square&logo=opencv&logoColor=5C3EE8" />
      <img src="https://img.shields.io/badge/Gazebo-181818?style=flat-square" />
      <img src="https://img.shields.io/badge/MuJoCo-181818?style=flat-square" />
    </td>
  </tr>
  <tr>
    <td><b>agents/ai</b></td>
    <td>
      <img src="https://img.shields.io/badge/Codex-181818?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMi4yODE5IDkuODIxMWE1Ljk4NDcgNS45ODQ3IDAgMCAwLS41MTU3LTQuOTEwOCA2LjA0NjIgNi4wNDYyIDAgMCAwLTYuNTA5OC0yLjlBNi4wNjUxIDYuMDY1MSAwIDAgMCA0Ljk4MDcgNC4xODE4YTUuOTg0NyA1Ljk4NDcgMCAwIDAtMy45OTc3IDIuOSA2LjA0NjIgNi4wNDYyIDAgMCAwIC43NDI3IDcuMDk2NiA1Ljk4IDUuOTggMCAwIDAgLjUxMSA0LjkxMDcgNi4wNTEgNi4wNTEgMCAwIDAgNi41MTQ2IDIuOTAwMUE1Ljk4NDcgNS45ODQ3IDAgMCAwIDEzLjI1OTkgMjRhNi4wNTU3IDYuMDU1NyAwIDAgMCA1Ljc3MTgtNC4yMDU4IDUuOTg5NCA1Ljk4OTQgMCAwIDAgMy45OTc3LTIuOTAwMSA2LjA1NTcgNi4wNTU3IDAgMCAwLS43NDc1LTcuMDcyOXptLTkuMDIyIDEyLjYwODFhNC40NzU1IDQuNDc1NSAwIDAgMS0yLjg3NjQtMS4wNDA4bC4xNDE5LS4wODA0IDQuNzc4My0yLjc1ODJhLjc5NDguNzk0OCAwIDAgMCAuMzkyNy0uNjgxM3YtNi43MzY5bDIuMDIgMS4xNjg2YS4wNzEuMDcxIDAgMCAxIC4wMzguMDUydjUuNTgyNmE0LjUwNCA0LjUwNCAwIDAgMS00LjQ5NDUgNC40OTQ0em0tOS42NjA3LTQuMTI1NGE0LjQ3MDggNC40NzA4IDAgMCAxLS41MzQ2LTMuMDEzN2wuMTQyLjA4NTIgNC43ODMgMi43NTgyYS43NzEyLjc3MTIgMCAwIDAgLjc4MDYgMGw1Ljg0MjgtMy4zNjg1djIuMzMyNGEuMDgwNC4wODA0IDAgMCAxLS4wMzMyLjA2MTVMOS43NCAxOS45NTAyYTQuNDk5MiA0LjQ5OTIgMCAwIDEtNi4xNDA4LTEuNjQ2NHpNMi4zNDA4IDcuODk1NmE0LjQ4NSA0LjQ4NSAwIDAgMSAyLjM2NTUtMS45NzI4VjExLjZhLjc2NjQuNzY2NCAwIDAgMCAuMzg3OS42NzY1bDUuODE0NCAzLjM1NDMtMi4wMjAxIDEuMTY4NWEuMDc1Ny4wNzU3IDAgMCAxLS4wNzEgMGwtNC44MzAzLTIuNzg2NUE0LjUwNCA0LjUwNCAwIDAgMSAyLjM0MDggNy44NzJ6bTE2LjU5NjMgMy44NTU4TDEzLjEwMzggOC4zNjQgMTUuMTE5MiA3LjJhLjA3NTcuMDc1NyAwIDAgMSAuMDcxIDBsNC44MzAzIDIuNzkxM2E0LjQ5NDQgNC40OTQ0IDAgMCAxLS42NzY1IDguMTA0MnYtNS42NzcyYS43OS43OSAwIDAgMC0uNDA3LS42Njd6bTIuMDEwNy0zLjAyMzFsLS4xNDItLjA4NTItNC43NzM1LTIuNzgxOGEuNzc1OS43NzU5IDAgMCAwLS43ODU0IDBMOS40MDkgOS4yMjk3VjYuODk3NGEuMDY2Mi4wNjYyIDAgMCAxIC4wMjg0LS4wNjE1bDQuODMwMy0yLjc4NjZhNC40OTkyIDQuNDk5MiAwIDAgMSA2LjY4MDIgNC42NnpNOC4zMDY1IDEyLjg2M2wtMi4wMi0xLjE2MzhhLjA4MDQuMDgwNCAwIDAgMS0uMDM4LS4wNTY3VjYuMDc0MmE0LjQ5OTIgNC40OTkyIDAgMCAxIDcuMzc1Ny0zLjQ1MzdsLS4xNDIuMDgwNUw4LjcwNCA1LjQ1OWEuNzk0OC43OTQ4IDAgMCAwLS4zOTI3LjY4MTN6bTEuMDk3Ni0yLjM2NTRsMi42MDItMS40OTk4IDIuNjA2OSAxLjQ5OTh2Mi45OTk0bC0yLjU5NzQgMS40OTk3LTIuNjA2Ny0xLjQ5OTdaIi8%2BPC9zdmc%2B" />
      <img src="https://img.shields.io/badge/Claude-181818?style=flat-square&logo=claude&logoColor=D97757" />
      <img src="https://img.shields.io/badge/MCP-181818?style=flat-square&logo=modelcontextprotocol&logoColor=white" />
      <img src="https://img.shields.io/badge/Vercel_AI_SDK-181818?style=flat-square&logo=vercel&logoColor=white" />
      <img src="https://img.shields.io/badge/scikit--learn-181818?style=flat-square&logo=scikitlearn&logoColor=F7931E" />
      <img src="https://img.shields.io/badge/NumPy-181818?style=flat-square&logo=numpy&logoColor=4DABCF" />
    </td>
  </tr>
  <tr>
    <td><b>frameworks</b></td>
    <td>
      <img src="https://img.shields.io/badge/Ruby_on_Rails-181818?style=flat-square&logo=rubyonrails&logoColor=D30001" />
      <img src="https://img.shields.io/badge/FastAPI-181818?style=flat-square&logo=fastapi&logoColor=009688" />
      <img src="https://img.shields.io/badge/Next.js-181818?style=flat-square&logo=nextdotjs&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td><b>databases</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-181818?style=flat-square&logo=postgresql&logoColor=4169E1" />
      <img src="https://img.shields.io/badge/SQLite-181818?style=flat-square&logo=sqlite&logoColor=0F80CC" />
      <img src="https://img.shields.io/badge/Redis-181818?style=flat-square&logo=redis&logoColor=FF4438" />
    </td>
  </tr>
  <tr>
    <td><b>tooling</b></td>
    <td>
      <img src="https://img.shields.io/badge/Helix-181818?style=flat-square&logo=helix&logoColor=A8A0D2" />
      <img src="https://img.shields.io/badge/Zed-181818?style=flat-square&logo=zedindustries&logoColor=58A6FF" />
      <img src="https://img.shields.io/badge/CMake-181818?style=flat-square&logo=cmake&logoColor=5C9FD8" />
      <img src="https://img.shields.io/badge/LLVM-181818?style=flat-square&logo=llvm&logoColor=white" />
      <img src="https://img.shields.io/badge/Git-181818?style=flat-square&logo=git&logoColor=F05032" />
      <img src="https://img.shields.io/badge/Docker-181818?style=flat-square&logo=docker&logoColor=2496ED" />
    </td>
  </tr>
  <tr>
    <td><b>operating systems</b></td>
    <td>
      <img src="https://img.shields.io/badge/macOS-181818?style=flat-square&logo=apple&logoColor=white" />
      <img src="https://img.shields.io/badge/Linux-181818?style=flat-square&logo=linux&logoColor=FCC624" />
    </td>
  </tr>
</table>

[Website](https://samadahmed.com)
