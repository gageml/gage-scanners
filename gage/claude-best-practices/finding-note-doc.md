Claude Code config that departs from a documented practice

A departure of one project's Claude Code configuration from a practice that
Claude Code's documentation states. The configuration is the project's
instruction files (`CLAUDE.md`, rules, skills, commands, agents) and its
settings files. The value opens with a line that names the project directory,
followed by a description of the departure that names the files involved and
the practice. The target is the attachment that holds the project's files as
the scan read them. `practice` metadata names the practice, `project_dir`
metadata gives the project directory, and `files` metadata lists the paths the
finding refers to, relative to the project directory.

The writer is either the scanner's own code or an agent. Code writes the
practices that can be checked exactly, such as a file's line count or a settings
key. An agent that read the project's files writes the practices that take
judgement, such as whether an instruction restates what the code shows.

The note describes the files at the time of the scan. It does not draw on
sessions, so it does not say whether the departure has affected any session.
