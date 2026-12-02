---
name: skill-reader
description: "Reads another skill file before I trust it, like a script from a stranger. Use before installing any public skill."
---

# Skill reader

Given a SKILL.md (or a folder), do the five-minute routine:
1. Open the file and read it top to bottom.
2. Search it for: run, install, download, send, delete.
3. For each hit, say where it appears and what it would make Claude do.
4. List every tool or file access it asks for.
5. Say, per hit: "makes sense for this skill" or "does not". Do not give a security score or invent numbers.

End with one line: keep going, or stop and why.
