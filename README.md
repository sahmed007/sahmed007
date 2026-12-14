<img src="./banner-optimized.gif" width="100%" alt="Animated butterfly" />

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
  <sub>Rust &middot; Updated Dec 14, 2026</sub>
</p>

<p>
  <a href="https://github.com/sahmed007/pid"><b>pid</b></a><br>
  Interactive PID temperature-control simulator built in Rust with egui<br>
  <sub>Rust &middot; Updated Dec 05, 2026</sub>
</p>

<p>
  <a href="https://github.com/sahmed007/rook"><b>rook</b></a><br>
  A lightweight process runner and supervisor written in C<br>
  <sub>C &middot; Updated Nov 20, 2026</sub>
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

<table width="100%">
  <tr>
    <th align="left" width="25%">discipline</th>
    <th align="left" width="75%">areas of exploration</th>
  </tr>
  <tr>
    <td>embedded systems</td>
    <td>bare-metal firmware, microcontrollers, peripheral drivers, RTOS</td>
  </tr>
  <tr>
    <td>robotics</td>
    <td>kinematics, dynamics, controls, motion planning, perception, autonomy</td>
  </tr>
  <tr>
    <td>systems programming</td>
    <td>memory, concurrency, networking, OS internals, performance</td>
  </tr>
</table>

<h4><ins>Tech Stack</ins></h4>

<table width="100%">
  <tr>
    <td><b>languages</b></td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Rust-181818?style=flat-square&amp;logo=rust&amp;logoColor=F74C00" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Rust-F0F0F0?style=flat-square&amp;logo=rust&amp;logoColor=F74C00" />
        <img src="https://img.shields.io/badge/Rust-181818?style=flat-square&amp;logo=rust&amp;logoColor=F74C00" alt="Rust" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Ruby-181818?style=flat-square&amp;logo=ruby&amp;logoColor=CC342D" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Ruby-F0F0F0?style=flat-square&amp;logo=ruby&amp;logoColor=CC342D" />
        <img src="https://img.shields.io/badge/Ruby-181818?style=flat-square&amp;logo=ruby&amp;logoColor=CC342D" alt="Ruby" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Python-181818?style=flat-square&amp;logo=python&amp;logoColor=FFD343" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Python-F0F0F0?style=flat-square&amp;logo=python&amp;logoColor=FFD343" />
        <img src="https://img.shields.io/badge/Python-181818?style=flat-square&amp;logo=python&amp;logoColor=FFD343" alt="Python" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/C-181818?style=flat-square&amp;logo=c&amp;logoColor=A8B9CC" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/C-F0F0F0?style=flat-square&amp;logo=c&amp;logoColor=A8B9CC" />
        <img src="https://img.shields.io/badge/C-181818?style=flat-square&amp;logo=c&amp;logoColor=A8B9CC" alt="C" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/C%2B%2B-181818?style=flat-square&amp;logo=cplusplus&amp;logoColor=659AD2" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/C%2B%2B-F0F0F0?style=flat-square&amp;logo=cplusplus&amp;logoColor=659AD2" />
        <img src="https://img.shields.io/badge/C%2B%2B-181818?style=flat-square&amp;logo=cplusplus&amp;logoColor=659AD2" alt="C++" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/TypeScript-181818?style=flat-square&amp;logo=typescript&amp;logoColor=3178C6" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/TypeScript-F0F0F0?style=flat-square&amp;logo=typescript&amp;logoColor=3178C6" />
        <img src="https://img.shields.io/badge/TypeScript-181818?style=flat-square&amp;logo=typescript&amp;logoColor=3178C6" alt="TypeScript" />
      </picture>
    </td>
  </tr>
  <tr>
    <td><b>hardware</b></td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/STM32-181818?style=flat-square&amp;logo=stmicroelectronics&amp;logoColor=4D9DE0" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/STM32-F0F0F0?style=flat-square&amp;logo=stmicroelectronics&amp;logoColor=4D9DE0" />
        <img src="https://img.shields.io/badge/STM32-181818?style=flat-square&amp;logo=stmicroelectronics&amp;logoColor=4D9DE0" alt="STM32" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/ESP32-181818?style=flat-square&amp;logo=espressif&amp;logoColor=E7352C" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/ESP32-F0F0F0?style=flat-square&amp;logo=espressif&amp;logoColor=E7352C" />
        <img src="https://img.shields.io/badge/ESP32-181818?style=flat-square&amp;logo=espressif&amp;logoColor=E7352C" alt="ESP32" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Nordic-181818?style=flat-square&amp;logo=nordicsemiconductor&amp;logoColor=00A9CE" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Nordic-F0F0F0?style=flat-square&amp;logo=nordicsemiconductor&amp;logoColor=00A9CE" />
        <img src="https://img.shields.io/badge/Nordic-181818?style=flat-square&amp;logo=nordicsemiconductor&amp;logoColor=00A9CE" alt="Nordic" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/ARM-181818?style=flat-square&amp;logo=arm&amp;logoColor=0091BD" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/ARM-F0F0F0?style=flat-square&amp;logo=arm&amp;logoColor=0091BD" />
        <img src="https://img.shields.io/badge/ARM-181818?style=flat-square&amp;logo=arm&amp;logoColor=0091BD" alt="ARM" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Raspberry_Pi-181818?style=flat-square&amp;logo=raspberrypi&amp;logoColor=A22846" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Raspberry_Pi-F0F0F0?style=flat-square&amp;logo=raspberrypi&amp;logoColor=A22846" />
        <img src="https://img.shields.io/badge/Raspberry_Pi-181818?style=flat-square&amp;logo=raspberrypi&amp;logoColor=A22846" alt="Raspberry Pi" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/FreeRTOS-181818?style=flat-square" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/FreeRTOS-F0F0F0?style=flat-square" />
        <img src="https://img.shields.io/badge/FreeRTOS-181818?style=flat-square" alt="FreeRTOS" />
      </picture>
    </td>
  </tr>
  <tr>
    <td><b>robotics</b></td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/ROS_2-181818?style=flat-square&amp;logo=ros&amp;logoColor=white" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/ROS_2-F0F0F0?style=flat-square&amp;logo=ros&amp;logoColor=24292F" />
        <img src="https://img.shields.io/badge/ROS_2-181818?style=flat-square&amp;logo=ros&amp;logoColor=white" alt="ROS 2" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/OpenCV-181818?style=flat-square&amp;logo=opencv&amp;logoColor=5C3EE8" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/OpenCV-F0F0F0?style=flat-square&amp;logo=opencv&amp;logoColor=5C3EE8" />
        <img src="https://img.shields.io/badge/OpenCV-181818?style=flat-square&amp;logo=opencv&amp;logoColor=5C3EE8" alt="OpenCV" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Gazebo-181818?style=flat-square" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Gazebo-F0F0F0?style=flat-square" />
        <img src="https://img.shields.io/badge/Gazebo-181818?style=flat-square" alt="Gazebo" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/MuJoCo-181818?style=flat-square" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/MuJoCo-F0F0F0?style=flat-square" />
        <img src="https://img.shields.io/badge/MuJoCo-181818?style=flat-square" alt="MuJoCo" />
      </picture>
    </td>
  </tr>
  <tr>
    <td><b>agents/ai</b></td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Codex-181818?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMi4yODE5IDkuODIxMWE1Ljk4NDcgNS45ODQ3IDAgMCAwLS41MTU3LTQuOTEwOCA2LjA0NjIgNi4wNDYyIDAgMCAwLTYuNTA5OC0yLjlBNi4wNjUxIDYuMDY1MSAwIDAgMCA0Ljk4MDcgNC4xODE4YTUuOTg0NyA1Ljk4NDcgMCAwIDAtMy45OTc3IDIuOSA2LjA0NjIgNi4wNDYyIDAgMCAwIC43NDI3IDcuMDk2NiA1Ljk4IDUuOTggMCAwIDAgLjUxMSA0LjkxMDcgNi4wNTEgNi4wNTEgMCAwIDAgNi41MTQ2IDIuOTAwMUE1Ljk4NDcgNS45ODQ3IDAgMCAwIDEzLjI1OTkgMjRhNi4wNTU3IDYuMDU1NyAwIDAgMCA1Ljc3MTgtNC4yMDU4IDUuOTg5NCA1Ljk4OTQgMCAwIDAgMy45OTc3LTIuOTAwMSA2LjA1NTcgNi4wNTU3IDAgMCAwLS43NDc1LTcuMDcyOXptLTkuMDIyIDEyLjYwODFhNC40NzU1IDQuNDc1NSAwIDAgMS0yLjg3NjQtMS4wNDA4bC4xNDE5LS4wODA0IDQuNzc4My0yLjc1ODJhLjc5NDguNzk0OCAwIDAgMCAuMzkyNy0uNjgxM3YtNi43MzY5bDIuMDIgMS4xNjg2YS4wNzEuMDcxIDAgMCAxIC4wMzguMDUydjUuNTgyNmE0LjUwNCA0LjUwNCAwIDAgMS00LjQ5NDUgNC40OTQ0em0tOS42NjA3LTQuMTI1NGE0LjQ3MDggNC40NzA4IDAgMCAxLS41MzQ2LTMuMDEzN2wuMTQyLjA4NTIgNC43ODMgMi43NTgyYS43NzEyLjc3MTIgMCAwIDAgLjc4MDYgMGw1Ljg0MjgtMy4zNjg1djIuMzMyNGEuMDgwNC4wODA0IDAgMCAxLS4wMzMyLjA2MTVMOS43NCAxOS45NTAyYTQuNDk5MiA0LjQ5OTIgMCAwIDEtNi4xNDA4LTEuNjQ2NHpNMi4zNDA4IDcuODk1NmE0LjQ4NSA0LjQ4NSAwIDAgMSAyLjM2NTUtMS45NzI4VjExLjZhLjc2NjQuNzY2NCAwIDAgMCAuMzg3OS42NzY1bDUuODE0NCAzLjM1NDMtMi4wMjAxIDEuMTY4NWEuMDc1Ny4wNzU3IDAgMCAxLS4wNzEgMGwtNC44MzAzLTIuNzg2NUE0LjUwNCA0LjUwNCAwIDAgMSAyLjM0MDggNy44NzJ6bTE2LjU5NjMgMy44NTU4TDEzLjEwMzggOC4zNjQgMTUuMTE5MiA3LjJhLjA3NTcuMDc1NyAwIDAgMSAuMDcxIDBsNC44MzAzIDIuNzkxM2E0LjQ5NDQgNC40OTQ0IDAgMCAxLS42NzY1IDguMTA0MnYtNS42NzcyYS43OS43OSAwIDAgMC0uNDA3LS42Njd6bTIuMDEwNy0zLjAyMzFsLS4xNDItLjA4NTItNC43NzM1LTIuNzgxOGEuNzc1OS43NzU5IDAgMCAwLS43ODU0IDBMOS40MDkgOS4yMjk3VjYuODk3NGEuMDY2Mi4wNjYyIDAgMCAxIC4wMjg0LS4wNjE1bDQuODMwMy0yLjc4NjZhNC40OTkyIDQuNDk5MiAwIDAgMSA2LjY4MDIgNC42NnpNOC4zMDY1IDEyLjg2M2wtMi4wMi0xLjE2MzhhLjA4MDQuMDgwNCAwIDAgMS0uMDM4LS4wNTY3VjYuMDc0MmE0LjQ5OTIgNC40OTkyIDAgMCAxIDcuMzc1Ny0zLjQ1MzdsLS4xNDIuMDgwNUw4LjcwNCA1LjQ1OWEuNzk0OC43OTQ4IDAgMCAwLS4zOTI3LjY4MTN6bTEuMDk3Ni0yLjM2NTRsMi42MDItMS40OTk4IDIuNjA2OSAxLjQ5OTh2Mi45OTk0bC0yLjU5NzQgMS40OTk3LTIuNjA2Ny0xLjQ5OTdaIi8%2BPC9zdmc%2B" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Codex-F0F0F0?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzI0MjkyRiIgZD0iTTIyLjI4MTkgOS44MjExYTUuOTg0NyA1Ljk4NDcgMCAwIDAtLjUxNTctNC45MTA4IDYuMDQ2MiA2LjA0NjIgMCAwIDAtNi41MDk4LTIuOUE2LjA2NTEgNi4wNjUxIDAgMCAwIDQuOTgwNyA0LjE4MThhNS45ODQ3IDUuOTg0NyAwIDAgMC0zLjk5NzcgMi45IDYuMDQ2MiA2LjA0NjIgMCAwIDAgLjc0MjcgNy4wOTY2IDUuOTggNS45OCAwIDAgMCAuNTExIDQuOTEwNyA2LjA1MSA2LjA1MSAwIDAgMCA2LjUxNDYgMi45MDAxQTUuOTg0NyA1Ljk4NDcgMCAwIDAgMTMuMjU5OSAyNGE2LjA1NTcgNi4wNTU3IDAgMCAwIDUuNzcxOC00LjIwNTggNS45ODk0IDUuOTg5NCAwIDAgMCAzLjk5NzctMi45MDAxIDYuMDU1NyA2LjA1NTcgMCAwIDAtLjc0NzUtNy4wNzI5em0tOS4wMjIgMTIuNjA4MWE0LjQ3NTUgNC40NzU1IDAgMCAxLTIuODc2NC0xLjA0MDhsLjE0MTktLjA4MDQgNC43NzgzLTIuNzU4MmEuNzk0OC43OTQ4IDAgMCAwIC4zOTI3LS42ODEzdi02LjczNjlsMi4wMiAxLjE2ODZhLjA3MS4wNzEgMCAwIDEgLjAzOC4wNTJ2NS41ODI2YTQuNTA0IDQuNTA0IDAgMCAxLTQuNDk0NSA0LjQ5NDR6bS05LjY2MDctNC4xMjU0YTQuNDcwOCA0LjQ3MDggMCAwIDEtLjUzNDYtMy4wMTM3bC4xNDIuMDg1MiA0Ljc4MyAyLjc1ODJhLjc3MTIuNzcxMiAwIDAgMCAuNzgwNiAwbDUuODQyOC0zLjM2ODV2Mi4zMzI0YS4wODA0LjA4MDQgMCAwIDEtLjAzMzIuMDYxNUw5Ljc0IDE5Ljk1MDJhNC40OTkyIDQuNDk5MiAwIDAgMS02LjE0MDgtMS42NDY0ek0yLjM0MDggNy44OTU2YTQuNDg1IDQuNDg1IDAgMCAxIDIuMzY1NS0xLjk3MjhWMTEuNmEuNzY2NC43NjY0IDAgMCAwIC4zODc5LjY3NjVsNS44MTQ0IDMuMzU0My0yLjAyMDEgMS4xNjg1YS4wNzU3LjA3NTcgMCAwIDEtLjA3MSAwbC00LjgzMDMtMi43ODY1QTQuNTA0IDQuNTA0IDAgMCAxIDIuMzQwOCA3Ljg3MnptMTYuNTk2MyAzLjg1NThMMTMuMTAzOCA4LjM2NCAxNS4xMTkyIDcuMmEuMDc1Ny4wNzU3IDAgMCAxIC4wNzEgMGw0LjgzMDMgMi43OTEzYTQuNDk0NCA0LjQ5NDQgMCAwIDEtLjY3NjUgOC4xMDQydi01LjY3NzJhLjc5Ljc5IDAgMCAwLS40MDctLjY2N3ptMi4wMTA3LTMuMDIzMWwtLjE0Mi0uMDg1Mi00Ljc3MzUtMi43ODE4YS43NzU5Ljc3NTkgMCAwIDAtLjc4NTQgMEw5LjQwOSA5LjIyOTdWNi44OTc0YS4wNjYyLjA2NjIgMCAwIDEgLjAyODQtLjA2MTVsNC44MzAzLTIuNzg2NmE0LjQ5OTIgNC40OTkyIDAgMCAxIDYuNjgwMiA0LjY2ek04LjMwNjUgMTIuODYzbC0yLjAyLTEuMTYzOGEuMDgwNC4wODA0IDAgMCAxLS4wMzgtLjA1NjdWNi4wNzQyYTQuNDk5MiA0LjQ5OTIgMCAwIDEgNy4zNzU3LTMuNDUzN2wtLjE0Mi4wODA1TDguNzA0IDUuNDU5YS43OTQ4Ljc5NDggMCAwIDAtLjM5MjcuNjgxM3ptMS4wOTc2LTIuMzY1NGwyLjYwMi0xLjQ5OTggMi42MDY5IDEuNDk5OHYyLjk5OTRsLTIuNTk3NCAxLjQ5OTctMi42MDY3LTEuNDk5N1oiLz48L3N2Zz4%3D" />
        <img src="https://img.shields.io/badge/Codex-181818?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMi4yODE5IDkuODIxMWE1Ljk4NDcgNS45ODQ3IDAgMCAwLS41MTU3LTQuOTEwOCA2LjA0NjIgNi4wNDYyIDAgMCAwLTYuNTA5OC0yLjlBNi4wNjUxIDYuMDY1MSAwIDAgMCA0Ljk4MDcgNC4xODE4YTUuOTg0NyA1Ljk4NDcgMCAwIDAtMy45OTc3IDIuOSA2LjA0NjIgNi4wNDYyIDAgMCAwIC43NDI3IDcuMDk2NiA1Ljk4IDUuOTggMCAwIDAgLjUxMSA0LjkxMDcgNi4wNTEgNi4wNTEgMCAwIDAgNi41MTQ2IDIuOTAwMUE1Ljk4NDcgNS45ODQ3IDAgMCAwIDEzLjI1OTkgMjRhNi4wNTU3IDYuMDU1NyAwIDAgMCA1Ljc3MTgtNC4yMDU4IDUuOTg5NCA1Ljk4OTQgMCAwIDAgMy45OTc3LTIuOTAwMSA2LjA1NTcgNi4wNTU3IDAgMCAwLS43NDc1LTcuMDcyOXptLTkuMDIyIDEyLjYwODFhNC40NzU1IDQuNDc1NSAwIDAgMS0yLjg3NjQtMS4wNDA4bC4xNDE5LS4wODA0IDQuNzc4My0yLjc1ODJhLjc5NDguNzk0OCAwIDAgMCAuMzkyNy0uNjgxM3YtNi43MzY5bDIuMDIgMS4xNjg2YS4wNzEuMDcxIDAgMCAxIC4wMzguMDUydjUuNTgyNmE0LjUwNCA0LjUwNCAwIDAgMS00LjQ5NDUgNC40OTQ0em0tOS42NjA3LTQuMTI1NGE0LjQ3MDggNC40NzA4IDAgMCAxLS41MzQ2LTMuMDEzN2wuMTQyLjA4NTIgNC43ODMgMi43NTgyYS43NzEyLjc3MTIgMCAwIDAgLjc4MDYgMGw1Ljg0MjgtMy4zNjg1djIuMzMyNGEuMDgwNC4wODA0IDAgMCAxLS4wMzMyLjA2MTVMOS43NCAxOS45NTAyYTQuNDk5MiA0LjQ5OTIgMCAwIDEtNi4xNDA4LTEuNjQ2NHpNMi4zNDA4IDcuODk1NmE0LjQ4NSA0LjQ4NSAwIDAgMSAyLjM2NTUtMS45NzI4VjExLjZhLjc2NjQuNzY2NCAwIDAgMCAuMzg3OS42NzY1bDUuODE0NCAzLjM1NDMtMi4wMjAxIDEuMTY4NWEuMDc1Ny4wNzU3IDAgMCAxLS4wNzEgMGwtNC44MzAzLTIuNzg2NUE0LjUwNCA0LjUwNCAwIDAgMSAyLjM0MDggNy44NzJ6bTE2LjU5NjMgMy44NTU4TDEzLjEwMzggOC4zNjQgMTUuMTE5MiA3LjJhLjA3NTcuMDc1NyAwIDAgMSAuMDcxIDBsNC44MzAzIDIuNzkxM2E0LjQ5NDQgNC40OTQ0IDAgMCAxLS42NzY1IDguMTA0MnYtNS42NzcyYS43OS43OSAwIDAgMC0uNDA3LS42Njd6bTIuMDEwNy0zLjAyMzFsLS4xNDItLjA4NTItNC43NzM1LTIuNzgxOGEuNzc1OS43NzU5IDAgMCAwLS43ODU0IDBMOS40MDkgOS4yMjk3VjYuODk3NGEuMDY2Mi4wNjYyIDAgMCAxIC4wMjg0LS4wNjE1bDQuODMwMy0yLjc4NjZhNC40OTkyIDQuNDk5MiAwIDAgMSA2LjY4MDIgNC42NnpNOC4zMDY1IDEyLjg2M2wtMi4wMi0xLjE2MzhhLjA4MDQuMDgwNCAwIDAgMS0uMDM4LS4wNTY3VjYuMDc0MmE0LjQ5OTIgNC40OTkyIDAgMCAxIDcuMzc1Ny0zLjQ1MzdsLS4xNDIuMDgwNUw4LjcwNCA1LjQ1OWEuNzk0OC43OTQ4IDAgMCAwLS4zOTI3LjY4MTN6bTEuMDk3Ni0yLjM2NTRsMi42MDItMS40OTk4IDIuNjA2OSAxLjQ5OTh2Mi45OTk0bC0yLjU5NzQgMS40OTk3LTIuNjA2Ny0xLjQ5OTdaIi8%2BPC9zdmc%2B" alt="Codex" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Claude-181818?style=flat-square&amp;logo=claude&amp;logoColor=D97757" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Claude-F0F0F0?style=flat-square&amp;logo=claude&amp;logoColor=D97757" />
        <img src="https://img.shields.io/badge/Claude-181818?style=flat-square&amp;logo=claude&amp;logoColor=D97757" alt="Claude" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/MCP-181818?style=flat-square&amp;logo=modelcontextprotocol&amp;logoColor=white" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/MCP-F0F0F0?style=flat-square&amp;logo=modelcontextprotocol&amp;logoColor=24292F" />
        <img src="https://img.shields.io/badge/MCP-181818?style=flat-square&amp;logo=modelcontextprotocol&amp;logoColor=white" alt="MCP" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Vercel_AI_SDK-181818?style=flat-square&amp;logo=vercel&amp;logoColor=white" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Vercel_AI_SDK-F0F0F0?style=flat-square&amp;logo=vercel&amp;logoColor=24292F" />
        <img src="https://img.shields.io/badge/Vercel_AI_SDK-181818?style=flat-square&amp;logo=vercel&amp;logoColor=white" alt="Vercel AI SDK" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/scikit--learn-181818?style=flat-square&amp;logo=scikitlearn&amp;logoColor=F7931E" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/scikit--learn-F0F0F0?style=flat-square&amp;logo=scikitlearn&amp;logoColor=F7931E" />
        <img src="https://img.shields.io/badge/scikit--learn-181818?style=flat-square&amp;logo=scikitlearn&amp;logoColor=F7931E" alt="scikit-learn" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/NumPy-181818?style=flat-square&amp;logo=numpy&amp;logoColor=4DABCF" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/NumPy-F0F0F0?style=flat-square&amp;logo=numpy&amp;logoColor=4DABCF" />
        <img src="https://img.shields.io/badge/NumPy-181818?style=flat-square&amp;logo=numpy&amp;logoColor=4DABCF" alt="NumPy" />
      </picture>
    </td>
  </tr>
  <tr>
    <td><b>frameworks</b></td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Ruby_on_Rails-181818?style=flat-square&amp;logo=rubyonrails&amp;logoColor=D30001" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Ruby_on_Rails-F0F0F0?style=flat-square&amp;logo=rubyonrails&amp;logoColor=D30001" />
        <img src="https://img.shields.io/badge/Ruby_on_Rails-181818?style=flat-square&amp;logo=rubyonrails&amp;logoColor=D30001" alt="Ruby on Rails" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/FastAPI-181818?style=flat-square&amp;logo=fastapi&amp;logoColor=009688" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/FastAPI-F0F0F0?style=flat-square&amp;logo=fastapi&amp;logoColor=009688" />
        <img src="https://img.shields.io/badge/FastAPI-181818?style=flat-square&amp;logo=fastapi&amp;logoColor=009688" alt="FastAPI" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Next.js-181818?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Next.js-F0F0F0?style=flat-square&amp;logo=nextdotjs&amp;logoColor=24292F" />
        <img src="https://img.shields.io/badge/Next.js-181818?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white" alt="Next.js" />
      </picture>
    </td>
  </tr>
  <tr>
    <td><b>databases</b></td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/PostgreSQL-181818?style=flat-square&amp;logo=postgresql&amp;logoColor=4169E1" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/PostgreSQL-F0F0F0?style=flat-square&amp;logo=postgresql&amp;logoColor=4169E1" />
        <img src="https://img.shields.io/badge/PostgreSQL-181818?style=flat-square&amp;logo=postgresql&amp;logoColor=4169E1" alt="PostgreSQL" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/SQLite-181818?style=flat-square&amp;logo=sqlite&amp;logoColor=0F80CC" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/SQLite-F0F0F0?style=flat-square&amp;logo=sqlite&amp;logoColor=0F80CC" />
        <img src="https://img.shields.io/badge/SQLite-181818?style=flat-square&amp;logo=sqlite&amp;logoColor=0F80CC" alt="SQLite" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Redis-181818?style=flat-square&amp;logo=redis&amp;logoColor=FF4438" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Redis-F0F0F0?style=flat-square&amp;logo=redis&amp;logoColor=FF4438" />
        <img src="https://img.shields.io/badge/Redis-181818?style=flat-square&amp;logo=redis&amp;logoColor=FF4438" alt="Redis" />
      </picture>
    </td>
  </tr>
  <tr>
    <td><b>tooling</b></td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Helix-181818?style=flat-square&amp;logo=helix&amp;logoColor=A8A0D2" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Helix-F0F0F0?style=flat-square&amp;logo=helix&amp;logoColor=A8A0D2" />
        <img src="https://img.shields.io/badge/Helix-181818?style=flat-square&amp;logo=helix&amp;logoColor=A8A0D2" alt="Helix" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Zed-181818?style=flat-square&amp;logo=zedindustries&amp;logoColor=58A6FF" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Zed-F0F0F0?style=flat-square&amp;logo=zedindustries&amp;logoColor=58A6FF" />
        <img src="https://img.shields.io/badge/Zed-181818?style=flat-square&amp;logo=zedindustries&amp;logoColor=58A6FF" alt="Zed" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/CMake-181818?style=flat-square&amp;logo=cmake&amp;logoColor=5C9FD8" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/CMake-F0F0F0?style=flat-square&amp;logo=cmake&amp;logoColor=5C9FD8" />
        <img src="https://img.shields.io/badge/CMake-181818?style=flat-square&amp;logo=cmake&amp;logoColor=5C9FD8" alt="CMake" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/LLVM-181818?style=flat-square&amp;logo=llvm&amp;logoColor=white" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/LLVM-F0F0F0?style=flat-square&amp;logo=llvm&amp;logoColor=24292F" />
        <img src="https://img.shields.io/badge/LLVM-181818?style=flat-square&amp;logo=llvm&amp;logoColor=white" alt="LLVM" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Git-181818?style=flat-square&amp;logo=git&amp;logoColor=F05032" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Git-F0F0F0?style=flat-square&amp;logo=git&amp;logoColor=F05032" />
        <img src="https://img.shields.io/badge/Git-181818?style=flat-square&amp;logo=git&amp;logoColor=F05032" alt="Git" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Docker-181818?style=flat-square&amp;logo=docker&amp;logoColor=2496ED" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Docker-F0F0F0?style=flat-square&amp;logo=docker&amp;logoColor=2496ED" />
        <img src="https://img.shields.io/badge/Docker-181818?style=flat-square&amp;logo=docker&amp;logoColor=2496ED" alt="Docker" />
      </picture>
    </td>
  </tr>
  <tr>
    <td><b>operating systems</b></td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/macOS-181818?style=flat-square&amp;logo=apple&amp;logoColor=white" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/macOS-F0F0F0?style=flat-square&amp;logo=apple&amp;logoColor=24292F" />
        <img src="https://img.shields.io/badge/macOS-181818?style=flat-square&amp;logo=apple&amp;logoColor=white" alt="macOS" />
      </picture>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Linux-181818?style=flat-square&amp;logo=linux&amp;logoColor=FCC624" />
        <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Linux-F0F0F0?style=flat-square&amp;logo=linux&amp;logoColor=FCC624" />
        <img src="https://img.shields.io/badge/Linux-181818?style=flat-square&amp;logo=linux&amp;logoColor=FCC624" alt="Linux" />
      </picture>
    </td>
  </tr>
</table>

<h4><ins>Repository Language Distribution</ins></h4>

<table width="100%">
  <tr>
    <td width="100%">
      <img src="./assets/languages-dark.svg#gh-dark-mode-only" width="100%" alt="Repository language distribution" />
      <img src="./assets/languages-light.svg#gh-light-mode-only" width="100%" alt="Repository language distribution" />
    </td>
  </tr>
</table>

<h4><ins>Elsewhere</ins></h4>

I write about my approach to crafting poetic software at <a href="https://samadahmed.com">samadahmed.com</a>.
