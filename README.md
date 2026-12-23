# second-brain-skills

Claude skills for personal knowledge management, so the notes you take today are easy to find and use later.

## Skills

| Skill | What it does |
|---|---|
| [progressive-summarization](skills/progressive-summarization/SKILL.md) | Turns a source or note into a layered, glanceable note |

## Install

**Claude Code**

```bash
git clone https://github.com/<your-username>/second-brain-skills.git
mkdir -p ~/.claude/skills
cp -r second-brain-skills/skills/progressive-summarization ~/.claude/skills/
```

**Claude app**

Compress the `skills/progressive-summarization` folder into a zip file and upload it in the skills settings. Availability depends on your plan and organization settings.

## Usage

Share a source or a note, then ask, for example:

- "Progressively summarise this article."
- "Add the next layer to this note."
- "Write the executive summary for this note."

## Credits

Progressive Summarization was created by Tiago Forte:

- [Part I: A Practical Technique for Designing Discoverable Notes](https://fortelabs.com/blog/progressive-summarization-a-practical-technique-for-designing-discoverable-notes/)
- [Part II: Examples and Metaphors](https://fortelabs.com/blog/progressive-summarization-ii-examples-and-metaphors/)
- [Part III: Guidelines and Principles](https://fortelabs.com/blog/progressive-summarization-iii-guidelines/)

This is an unofficial project, inspired by his work on building a second brain. It is not affiliated with or endorsed by Tiago Forte or Forte Labs.
