# The OpenAfterHours.club

  > Open-source tooling for the analysts, engineers and anyone working with data - especially those working within the regulatory space. This is the work that
  > rarely makes the slide deck but makes a difference — written by engineers, for EVERYONE, in the
  > small hours.

  **Landing page** → [openafterhours.club](https://openafterhours.github.io)

  ## What we have shipped

  | Repo | What it does |
  | --- | --- |
  | [`rwa_calculator`](https://github.com/OpenAfterHours/rwa_calculator) | UK Credit Risk & Counterparty Credit Risk RWA engine for CRR (Basel 3.0) and Basel 3.1 (PRA PS1/26). Standardised, F-IRB, A-IRB, Slotting. Polars all the way down. |
  | [`moonlit`](https://github.com/OpenAfterHours/moonlit) | Bundle a uv-managed project — or a whole uv workspace — into a single self-contained zipapp per PEP 441. No installer, no host venv, just one `.pyz`. |
  | [`watchfire`](https://github.com/OpenAfterHours/watchfire) | Static analysis for UK financial regulatory citations in Python code. |
  | [`mooring`](https://github.com/OpenAfterHours/mooring) | Mooring is a single-file app (mooring.pyz / mooring.exe) that lets a team of data analysts pull, edit, and push marimo notebooks stored in a shared GitHub repo — without git installed on their machines. |
  | [`hailer`](https://github.com/OpenAfterHours/hailer) | Hailer is a cli tool that allows analysts to quickly analyse their data and contain the python code within a container so that the agent can only interact with what you want it to. |
  | [`abeam`](https://github.com/OpenAfterHOurs/abeam) | Abeam is a cli tool that allows users to use Claude/Copilot/Code/Hailer and have easy access to tools to see what the agent is doing (file viewer/git/note space/multi agent viewer/shell) in the same cli view| 

  ## Why we are building these tools?

  The back office protects the public - especially the regulatory work - but it shouldn't cost the bank millions to comply.

  - We are **Open source by default.** Capital-adequacy code shouldn't be a black box.
    Every formula in the open, every assumption auditable, every result
    reproducible from the same `.lock` file.
  - **Lowest possible overhead.** Compliance work doesn't generate revenue —
    every hour spent on it is a tax on the bank and it's consumers. Polars and uv keep that tax
    small. Millions of exposures in seconds, not hours.
  - **Built after hours.** Maintained by engineers in the spare hours
    that don't belong to a quarterly cycle — which is, it turns out, exactly
    when good infrastructure tends to get written.

  ## Stack

  Python · Rust · Polars · DuckDB ·uv · marimo

  ## Get involved

  Issues and discussions welcome on any repo. If you've shipped this
  kind of code in a bank and want a place to do the open-source version,
  this is it.
