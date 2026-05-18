# PRNTR

Polymarket BTC 5-minute trading research and execution system with a control panel, live event-window tracking, paper trading, and strategy experiments.

> Source code is private. This repo is a public technical showcase for hiring/portfolio review.

## What I Built

- Flask control panel/PWA for monitoring settings, balances, current market window, commands, and bot state.
- VPS trading worker that consumes live market data, tracks event windows, manages orders, and writes structured logs.
- MongoDB-backed settings/state layer used as the control-panel source of truth.
- Manual, signal-driven, and agent-assisted trading modes with configurable amounts and runtime toggles.
- Shadow/paper trading agent for testing strategies against live market windows without committing capital.
- Research scripts for replaying signals, backtesting BTC 5-minute windows, training PPO/offline policies, and inspecting trade outcomes.
- Deployment workflow using VPS runtime, service scripts, and PM2-style process management.

## Technical Scope

- **Backend/runtime:** Python, Flask, httpx, WebSockets, MongoDB, Paramiko
- **Research/ML:** Torch, PPO-style training, offline policy experiments, signal replay tooling
- **Automation/data:** Playwright for market inspection and browser-level data workflows
- **Ops:** VPS deployment scripts, PM2 ecosystem config, event logs, health/status views

## Engineering Notes

- Built around event windows instead of generic candles, because Polymarket BTC 5-minute markets reset constantly.
- Kept live control settings in Mongo/UI state so runtime behavior could be changed without editing server files.
- Separated live execution, paper/shadow execution, replay research, and model training into different workflows.
- Added structured logs to make every market window reviewable after the fact.

