# GitLab MR Comment Analyser

A lightweight, browser-based tool that analyses merge request review activity in GitLab projects — built to give Scrum Masters and Engineering Leads visibility into code review participation, response times, and review load distribution, without needing access to GitLab's admin reporting tools.

**[Live Demo →](#)** *(https://dhruvmts-wq.github.io/gitlab-mr-analyser/)*

## Why I built this

As a Scrum Master supporting Agile delivery teams, I needed a fast way to understand who was actually reviewing code, how balanced that load was across the team, and how long reviews were taking — without digging through GitLab's UI MR by MR. GitLab doesn't expose this kind of analysis out of the box, so I built it myself.

The tool runs entirely in the browser. No backend, no data leaves your machine — your GitLab token is used only to call the GitLab API directly from the page and is never transmitted anywhere else.

## What it does

Point it at any GitLab project (with a Personal Access Token) and a date range, and it analyses every merge request and its discussion threads to surface three views:

**Participants**
Breaks down comment activity per team member — top-level comments, replies, comments made as a reviewer (on someone else's MR) vs on their own MR. Useful for spotting review load imbalance or team members who aren't engaging in review discussions.

**Duration Analytics**
For merged MRs, calculates cycle time, time to first comment, and average reply time (median across all MRs with sufficient data) — giving a quick read on review responsiveness and bottlenecks.

**Top MRs**
Surfaces the merge requests with the most discussion activity — often a signal of complexity, contention, or a story that needed more upfront clarity.

All views support filtering by user and exporting to CSV.

## How it works

- Pure HTML/CSS/JS — no build step, no dependencies, runs as a single file in any browser
- Calls the GitLab REST API directly (`PRIVATE-TOKEN` header) to fetch MRs and their discussion threads, handling pagination automatically
- Computes reply-time deltas by walking each discussion thread chronologically
- Built with the help of Claude (Anthropic) as a coding assistant — this was my first real project working hands-on with AI-assisted development, and it shaped how I think about pairing AI tooling with delivery work since

## Tech

`HTML` `CSS` `Vanilla JavaScript` `GitLab REST API`

## Usage

1. Open `index.html` in any browser (or visit the GitHub Pages link above)
2. Enter your GitLab project URL and a Personal Access Token with `read_api` scope
3. Select a date range
4. Review the breakdown across the three tabs, filter as needed, export to CSV if required

Your token stays in your browser session and is used solely for direct calls to the GitLab API.
---

Built by [Dhruv S.](https://linkedin.com/in/dhruvsridharan) — Scrum Master / Agile Delivery Lead
