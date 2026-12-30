## About

> Issue Reproduction & Isolation · System-Level Issue Analysis · Root Cause Support · Escalation · AI-Assisted Analysis (Human-in-the-Loop)

I use structure-based reasoning to identify failure conditions and clarify responsibility boundaries.

I tend to approach human–AI interaction problems  
as questions of responsibility boundaries before considering capability.

## Main Work

- **Structure-based Reasoning Core / Axis Loss**  
  I document how systems lose track of relevant constraints, timing, or structural relationships across layers.  
  The work examines failure boundaries, responsibility attribution, and constraints that cannot be resolved within a given scope.  
  Systems involving large language models are one set of examples.

  → https://github.com/aNitMotD/structure-based-reasoning-core

- **Structural Motifs**  
  I trace how an observation about a problem’s structure develops into a solution, from algorithmic problems to tool development.  
  I choose the motif and search direction, then review and revise the abstractions behind AI-assisted designs and implementations.  
  The repository pairs these motifs with explanations and, where available, working code.

  → https://github.com/aNitMotD/structural-motifs

## Open Source Contributions

- **FFmpeg — Frame Loss During Stream Copy**  
  While building Static Pattern Generator, I found one missing frame in a one-hour video with 108,000 expected frames.  
  I reduced the case to a single input under one second, reproduced the loss on Linux and Windows, and submitted a sample, an automated reproducer, and diagnostic results.

  → https://code.ffmpeg.org/FFmpeg/FFmpeg/issues/27410

  A contributor used my reproducer to verify a proposed fix for the stream termination logic and included a FATE regression test in the pull request.

  → https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/27422

- **Microsoft 365 Copilot RCA Notes**  
  → https://github.com/SnosMe/awakened-poe-trade/issues/1737

## Tools & Experiments

- **Static Pattern Generator**  
  A Python and FFmpeg tool for creating 4K HDR10 display test videos with silent audio.  
  It encodes a short video segment once, then reuses it through stream copy to produce up to an hour of playback.

  → https://github.com/aNitMotD/static-pattern-generator

- **Structural Analysis Skill (from Structural Analysis Entry)**  
  An AI skill that helps guide structural analysis across domains while leaving interpretation and judgment to the user.

  → https://github.com/aNitMotD/structural-analysis-entry/tree/main/skill/structural-analysis

- **Zero Reflect**  
  An experimental AI model designed to test whether my own judgment axis, isolated separately, could be implemented under minimal conditions.

  → https://github.com/aNitMotD/zero-reflect

## Other Work

- **Structural Analysis Entry**  
  Introductory materials on general structural analysis, separate from my own formalization in Structure-based Reasoning Core.

  → https://github.com/aNitMotD/structural-analysis-entry

## Archived Work

- **ZR-UX** — An exploratory UX model for Zero Reflect (archived).  
  → https://github.com/aNitMotD/zr-ux

## Professional Experience

**QA Tester · B2B Software Quality Assurance · May 2020–Present**

- Use functional and behavioral testing to isolate the conditions under which issues occur.
- Report observed behavior separately from reproduction steps and hypotheses about the cause.
- Translate developers’ explanations into testable conditions and testers’ observations into reproducible cases for developers.
- When an issue extends beyond my team’s scope, document the evidence, failure conditions, and responsibility boundaries to support technical escalation.

## Scope Note

The professional experience above describes my work in QA.  
My public repositories and open source contributions are independent personal projects.

The analytical materials document observations across everyday interactions with people and systems, including AI.  
They do not prescribe workplace procedures or operational practices.  
For executable tools, code, and AI skills, each repository defines its own scope, usage, and license terms.
