# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Engine skeleton in `index.html`: inline JSON game data, pure game logic separate from rendering, and data validation that logs content errors to the console.
- Scenes with choices that change health, money, sanity, day, items and flags.
- Route list after each city's scenes, with travel costing days and money. The full 10-city, 12-route graph is in, but only London, Paris and Singapore have scenes so far.
- HUD with city, day vs par, health, money and sanity.
- Win screen with days vs par and the cities visited; loss screen for health, money or sanity at 0 or passing day 45 (placeholders until the crisis rules are built).
