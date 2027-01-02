---
layout: project
title: Island Planner
description: A free planner that turns a few months of goals into a game, with a 3D island that grows as you finish tasks.
technologies:
  - Product Design
  - JavaScript
  - Three.js
featured: true
order: 2
permalink: /projects/island-planner/
image: /assets/images/island-planner/island.jpg
imagealt: Voxel island with a windmill, library, garage, clock tower and cabin on a blue sea.
---

<style>
.island-planner .actions { display:flex; flex-wrap:wrap; gap:.85rem; margin:1.75rem 0 2.25rem; }
.island-planner .actions a { display:inline-block; padding:.8rem 1.25rem; border:1px solid currentColor; border-radius:6px; font-weight:700; text-decoration:none; }
.island-planner .actions a:hover, .island-planner .actions a:focus-visible { text-decoration:underline; }
.island-planner figure { margin:2rem 0; }
.island-planner figure img { display:block; width:100%; height:auto; border-radius:6px; }
.island-planner figcaption { color:#c4bec2; font-size:.875rem; line-height:1.6; margin-top:.65rem; }
</style>

<div class="island-planner" markdown="1">

<div class="actions">
  <a href="https://cf028.github.io/planner/">Open the planner</a>
  <a href="https://cf028.github.io/planner/?demo">Try a fresh sample island</a>
  <a href="https://github.com/cf028/planner">View the code</a>
</div>

## Project overview

Island Planner builds a day-by-day plan from one short form. Each finished task lays bricks on a 3D island, and a new landmark goes up every week. Each new term or season brings an island with a different look. It runs in the browser, and it is free with no account.

I wanted a planner I would come back to, so it had to be something I liked looking at and could recover with after a bad week. There are no streaks, and missing a day costs nothing. Any part of the plan can be added, changed or removed while it is running.

<figure>
  <img src="{{ '/assets/images/island-planner/today.jpg' | relative_url }}" alt="Today page with the island above a week strip, main quests and an exam countdown." loading="lazy">
  <figcaption>The Today page, shown with sample data.</figcaption>
</figure>

## What it does

- **Schedule:** fits study, meals, workouts and supplements around classes and calendar events, with reminders on your phone
- **Repeating tasks:** takes any pattern in plain words, such as every 10 days or the first Friday of the month
- **School:** books study time backwards from each exam, paper and reading, and projects a GPA
- **Fitness:** builds workouts of 15 to 90 minutes around a goal, suggests the next weight, shades a body map as each muscle gets its weekly sets, and can track a weight average
- **Sports:** plans strength work around practices, games and the season
- **Safety:** sets age and size limits on fitness, meal and weight features
- **Meals:** writes recipes that follow allergies and food rules, with a shopping list, and sizes every recipe so the day meets its targets however many meals there are. Portions follow changes to steps and workouts
- **Weekly check:** compares real progress with the plan, looks at steps, sleep, lifts and body fat, and adjusts food and training. It backs off when someone says they feel unwell
- **Skincare:** suggests a short routine for what someone wants and how their skin is
- **Teeth:** writes a morning and night routine, with a two-minute brushing guide and checkup reminders
- **Movement breaks:** offers short games for any age, with nothing to count
- **Supplements:** gives ideas for each goal, and warns about daily limits and health conditions before anything is added
- **Money:** shows what is free to spend after bills and savings, and tracks budgets, debts and shared costs
- **Applications:** books time to write each internship or job application before it closes
- **Friends:** lets people visit each other's islands and build together
- **Focus:** runs timed sessions that build the week's landmark, with four original lo-fi beats, a browser extension that blocks other sites, and an Android app that pins the phone
- **Voice:** takes spoken updates hands-free, with an optional link for Meta glasses

<figure>
  <img src="{{ '/assets/images/island-planner/plan.jpg' | relative_url }}" alt="Calendar page showing a week of classes, study blocks, meals and workouts." loading="lazy">
  <figcaption>The planner fills the gaps in a real week.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/island-planner/gym.jpg' | relative_url }}" alt="Workout page with a list of lifts beside a front and back body map." loading="lazy">
  <figcaption>The body map shows which muscles have had enough work this week.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/island-planner/courses.jpg' | relative_url }}" alt="School page with classes shown as books on a shelf above a study game." loading="lazy">
  <figcaption>Classes sit on a shelf, and a study game brings back the questions you missed.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/island-planner/focus.jpg' | relative_url }}" alt="Focus session with a large timer above a half-built library on the sea." loading="lazy">
  <figcaption>In a focus session, the building goes up as the timer runs.</figcaption>
</figure>

## How it was made

I set the goals, chose the features and directed the design. The code was written with Claude, Anthropic's AI model, over many rounds of feedback.

The planner is plain JavaScript with Three.js for the island. The planning and training rules come from published research, listed in the project notes. Plans stay in the visitor's browser. Anyone who wants the same plan on several devices can sync it through a private GitHub repository they own.

[Read how it works on GitHub](https://github.com/cf028/planner/blob/main/docs/HOW-IT-WORKS.md)

</div>
