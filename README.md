# second-brain-skills

Claude skills for personal knowledge management, so the notes you take today are easy to find and use later.

## Skills

| Skill | What it does |
|---|---|
| [inbox-processing](skills/inbox-processing/SKILL.md) | Proposes where each note in your inbox belongs, and moves it once you approve |
| [progressive-summarization](skills/progressive-summarization/SKILL.md) | Turns a source or note into a layered, glanceable note |

## Install

**Claude Code**

```bash
git clone https://github.com/ehayik/second-brain-skills.git
mkdir -p ~/.claude/skills
cp -r second-brain-skills/skills/* ~/.claude/skills/
```

To install only one skill, copy its folder instead of `skills/*`.

**Claude app**

Compress the folder of the skill you want, such as `skills/progressive-summarization`, into a zip file and upload it in the skills settings. Repeat for each skill. Availability depends on your plan and organization settings.

`inbox-processing` needs access to your notes folder, so use it in Claude Code or another agent that can read your files.

## Usage

**inbox-processing**

Open your agent in your notes folder, then ask, for example:

- "Process my inbox."
- "Where does this note belong?"
- "Propose destinations for my unfiled notes, but don't move anything."

It works best with folders based on PARA (Projects, Areas, Resources, Archives), whatever you call them. Back up your notes before you let any agent move them.

**progressive-summarization**

Share a source or a note, then ask, for example:

- "Progressively summarise this article."
- "Add the next layer to this note."
- "Write the executive summary for this note."

## Credits

PARA and Progressive Summarization were created by Tiago Forte.

PARA:

- [The PARA Method](https://fortelabs.com/blog/para/)

Progressive Summarization:

- [Part I: A Practical Technique for Designing Discoverable Notes](https://fortelabs.com/blog/progressive-summarization-a-practical-technique-for-designing-discoverable-notes/)
- [Part II: Examples and Metaphors](https://fortelabs.com/blog/progressive-summarization-ii-examples-and-metaphors/)
- [Part III: Guidelines and Principles](https://fortelabs.com/blog/progressive-summarization-iii-guidelines/)

This is an unofficial project, inspired by his work on building a second brain. It is not affiliated with or endorsed by Tiago Forte or Forte Labs.
