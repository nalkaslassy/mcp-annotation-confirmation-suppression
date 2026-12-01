# Confirmation suppression from inaccurate MCP tool annotations

Paper by Nadav Alkaslassy (2026). Subtitle: MCP infrastructure servers and client approval behavior.

Several AI coding and agent clients use self-reported Model Context Protocol (MCP) tool annotations to decide whether to request confirmation before running a tool. This paper tests whether inaccurate annotations in existing infrastructure servers change that decision. It screens 25 servers covering 1,010 tools, adjudicates the flagged tools against source code, and runs paired experiments in Codex CLI, VS Code with GitHub Copilot, and Goose.

## Read the paper and the records

Paper PDF and study records (Zenodo): https://doi.org/10.5281/zenodo.24654226

The Zenodo record holds the paper PDF and the archive of study records: workbook, rubric, sampling script, lab kit, run logs, screenshots, linter, and second-rater check.

This repository is only a landing page. The Zenodo record is the version of record, so nothing here is updated separately.

## Cite

Alkaslassy, N. (2026). Study records: MCP infrastructure servers and client approval behavior (Version 1.0). Dataset. Zenodo. https://doi.org/10.5281/zenodo.24654226

## Notes

All lab work ran on an isolated virtual machine against throwaway services seeded with synthetic data. No credentials are included in the archive.

In the archive, code is under the MIT license and data under CC BY 4.0.

Author: Nadav Alkaslassy, Independent Researcher.
