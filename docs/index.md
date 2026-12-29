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

<svg class="ap-network"
     viewBox="0 0 1200 220"
     preserveAspectRatio="xMaxYMid slice"
     xmlns="http://www.w3.org/2000/svg"
     aria-hidden="true"
     focusable="false">
<defs>
<filter id="ap-glow" x="-50%" y="-50%" width="200%" height="200%">
<feGaussianBlur stdDeviation="3" result="blur"/>
<feMerge>
<feMergeNode in="blur"/>
<feMergeNode in="blur"/>
<feMergeNode in="SourceGraphic"/>
</feMerge>
</filter>
</defs>

  <g class="ap-links">
    <path d="M440 130 L560 40 L720 60 L860 90 L1060 80 L1200 110"/>
    <path d="M500 220 L600 200 L640 120 L800 160 L980 150 L1120 180 L1200 160"/>
    <path d="M560 40 L640 120 L700 190"/>
    <path d="M720 60 L800 160 L900 210"/>
    <path d="M860 90 L940 30 L1020 20 L1160 40 L1200 20"/>
    <path d="M940 30 L980 150 L1060 80 L1160 40"/>
    <path d="M800 160 L860 90"/>
    <path d="M1060 80 L1120 180"/>
    <path d="M700 190 L800 160"/>
    <path d="M640 120 L720 60"/>
  </g>

  <g class="ap-pulses" filter="url(#ap-glow)">
    <path pathLength="100" style="--d: 7s; --t: 0s"
          d="M440 130 L560 40 L720 60 L860 90 L1060 80 L1200 110"/>
    <path pathLength="100" style="--d: 9s; --t: -3s"
          d="M500 220 L600 200 L640 120 L800 160 L980 150 L1120 180 L1200 160"/>
    <path pathLength="100" style="--d: 6s; --t: -1.5s"
          d="M860 90 L940 30 L1020 20 L1160 40 L1200 20"/>
    <path pathLength="100" style="--d: 5s; --t: -4s"
          d="M940 30 L980 150 L1060 80 L1160 40"/>
    <path pathLength="100" style="--d: 4s; --t: -2s"
          d="M720 60 L800 160 L900 210"/>
  </g>

  <g class="ap-nodes">
    <circle cx="560" cy="40" r="2.5"/>
    <circle cx="640" cy="120" r="2.5"/>
    <circle cx="720" cy="60" r="2.5"/>
    <circle cx="800" cy="160" r="2.5"/>
    <circle cx="860" cy="90" r="2.5"/>
    <circle cx="940" cy="30" r="2.5"/>
    <circle cx="980" cy="150" r="2.5"/>
    <circle cx="1060" cy="80" r="2.5"/>
    <circle cx="1120" cy="180" r="2.5"/>
    <circle cx="1160" cy="40" r="2.5"/>
    <circle cx="700" cy="190" r="2.5"/>
    <circle cx="600" cy="200" r="2.5"/>
    <circle cx="1020" cy="20" r="2.5"/>
  </g>
</svg>

<div class="ap-hero-text">
  <p class="ap-kicker">Professional Analytics</p>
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
