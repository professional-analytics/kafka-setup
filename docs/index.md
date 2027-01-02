---
title: Kafka Setup
hide:
  - navigation
  - toc
---

<!-- Authoring and maintenance guidelines:
- On a page that could be read aloud,
  use two asterisks instead of backticks for code.
- Keep instructions general and reusable across projects.
- Avoid course-specific references.
- Preserve instructional details, e.g., change directory (cd).
- Group numbered instructions together, followed by commands.
- Instruct users to run one command at a time.
- Separate individual commands with a blank line.
- Keep multiline commands together without blank lines.
- Explain command chaining when introduced.
- Prefer standard, portable syntax.
- Minimize OS-specific branches and user decisions.
- Avoid brittle duplication of command arguments in prose.
- Keep version numbers consistent for global find and replace.
- Prefer safe, reliable, idempotent operations.
- Protect existing installations, configurations, and data.
- Preserve tested commands unless a change is necessary.
- Make minimal edits. Avoid unnecessary prose.
- Do not assume prior page.
- Make opening assumptions / instructions safe to repeat.
- Preserve terminal names across pages:
  kafka, topic, producer, consumer.
-->

<div class="ap-hero">

<!-- Messages flow into a broker, and each color leaves on its own topic. -->
<svg class="ap-art"
     viewBox="340 6 312 162"
     preserveAspectRatio="xMaxYMid meet"
     xmlns="http://www.w3.org/2000/svg"
     aria-hidden="true"
     focusable="false">
  <path class="ap-line" d="M350 40 L430 85 M510 85 L560 40 H648"/>
  <text class="ap-small" x="604" y="31">Topic 1</text>
  <path class="ap-line" d="M350 85 L430 85 M510 85 L560 85 H648"/>
  <text class="ap-small" x="604" y="76">Topic 2</text>
  <path class="ap-line" d="M350 130 L430 85 M510 85 L560 130 H648"/>
  <text class="ap-small" x="604" y="121">Topic 3</text>
  <circle class="ap-message" style="--ap-k: 0.05; --in: 45; --out: -45; animation-delay: -0.5s" r="5" fill="var(--ap-c1)"/>
  <circle class="ap-message" style="--ap-k: 0.16; --in: -45; --out: 0; animation-delay: -1.4s" r="5" fill="var(--ap-c2)"/>
  <circle class="ap-message" style="--ap-k: 0.27; --in: 0; --out: 45; animation-delay: -2.4s" r="5" fill="var(--ap-c3)"/>
  <circle class="ap-message" style="--ap-k: 0.38; --in: 45; --out: -45; animation-delay: -3.4s" r="5" fill="var(--ap-c1)"/>
  <circle class="ap-message" style="--ap-k: 0.49; --in: -45; --out: 0; animation-delay: -4.4s" r="5" fill="var(--ap-c2)"/>
  <circle class="ap-message" style="--ap-k: 0.61; --in: 0; --out: 45; animation-delay: -5.5s" r="5" fill="var(--ap-c3)"/>
  <circle class="ap-message" style="--ap-k: 0.72; --in: 45; --out: -45; animation-delay: -6.5s" r="5" fill="var(--ap-c1)"/>
  <circle class="ap-message" style="--ap-k: 0.83; --in: -45; --out: 0; animation-delay: -7.5s" r="5" fill="var(--ap-c2)"/>
  <circle class="ap-message" style="--ap-k: 0.94; --in: 0; --out: 45; animation-delay: -8.4s" r="5" fill="var(--ap-c3)"/>
  <rect class="ap-box" x="430" y="60" width="80" height="50" rx="6" stroke="var(--ap-c1)"/>
  <text x="470" y="90">Broker</text>
</svg>

<div class="ap-hero-text">
  <p class="ap-kicker"><a href="https://github.com/professional-analytics">Professional Analytics</a></p>
  <h1>Kafka setup.</h1>
  <p class="ap-lede">Stream messages.</p>
  <p class="ap-lede">Once per computer; takes about 40 minutes.</p>
</div>

<button type="button" class="ap-animation-toggle" hidden>Pause animation</button>

</div>

<div class="ap-os-picker"></div>

Apache Kafka is a message broker used in streaming data projects.
It runs as a local service on your machine and must be installed and
running before the producers or consumers can work.

## Before You Start

Complete [Set Up Python](https://professional-analytics.github.io/setup/)
first if you need **to install VS Code** and the other project tools.

## Set Up Kafka (Once Per Machine)

This setup is done once and reused across streaming projects.

If Kafka is **already installed** and working on your machine,
continue with [Kafka Workflows](https://professional-analytics.github.io/kafka/).

<div class="ap-os" data-os="windows" markdown>

!!! note "Windows: start with WSL"

    Kafka runs in **WSL** (Windows Subsystem for Linux) on Windows.
    Read [Windows and WSL](windows-wsl.md) first.
    The setup steps are the same, but the terminal environment is different.

</div>

## Steps

Work in order. Each step ends with a check;
mark a step done only after its check passes.
Check marks are saved in this browser only.
Use **Clear all** to start over, for example on a new computer.

<div class="ap-setup-progress" data-progress-key="kafka-setup" markdown="1">

<div class="ap-progress-summary" hidden>
  <strong>Your progress</strong>
  <span class="ap-progress-count" aria-live="polite">0/2</span>
  <progress value="0" max="2" aria-label="Setup progress"></progress>
  <button type="button" class="ap-progress-clear">Clear all</button>
</div>

1. [Windows and WSL](windows-wsl.md) (Windows only;
   on macOS or Linux, mark it done) <span class="ap-time">10 min</span>
2. [Set Up Kafka](set-up-kafka.md) <span class="ap-time">30 min</span>

</div>

## Troubleshooting

Kafka setup is the step where most issues occur.
Common problems include:

- Kafka not found in PATH
- WSL not installed or not configured (Windows)
- Java not installed

If things don't work, try a web search or an AI assistant.
When asking for help, share your commands, results, and screenshots.
