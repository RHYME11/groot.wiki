# Groot

Groot is a ROOT-based interactive analysis application for browsing ROOT objects, drawing histograms, placing analysis markers, fitting peaks, projecting 2D histograms, and working through an optional GUI browser named Histomatic.

This wiki documents the current user-facing behavior. It is intentionally compact: each page covers one major part of the workflow and avoids older experimental notes that are not reflected in the current code.

## Contents

| Page | Summary |
| --- | --- |
| [[Getting Started]] | Build Groot, configure the CERN ROOT environment, launch the executable, and understand startup input files. |
| [[GUI Mode]] | Use the Histomatic GUI, including its buttons, draw controls, tree browser, information panel, and current placeholders. |
| [[Hot Keys]] | Reference all currently defined keyboard and mouse controls for Groot canvases. |
| [[Optional Plugins]] | Configure optional plugins, use their Histomatic actions, and understand interactive sessions and cleanup behavior. |

## Overview

Groot runs as a ROOT interactive application with additional histogram and canvas behavior. It can be used from the prompt alone or with the Histomatic GUI.

The current wiki focuses on:

- Compiling and launching Groot.
- Required CERN ROOT setup.
- GUI controls that are currently connected in the source code.
- Keyboard and mouse actions that are currently handled by Groot canvases.
- Optional plugin discovery, actions, and interactive behavior.

## Current Scope

| Topic | Status |
| --- | --- |
| Build and startup | Documented in [[Getting Started]]. |
| GUI controls | Documented in [[GUI Mode]]. |
| Keyboard and mouse controls | Documented in [[Hot Keys]]. |
| Optional plugins | Documented in [[Optional Plugins]]. |
| Undefined GUI buttons or incomplete options | Listed as placeholders or partial implementations. |

## Notes

GitHub Wiki pages are generated from Markdown files. The page title is normally taken from the file name, while the first `#` heading is the visible article title inside the page.
