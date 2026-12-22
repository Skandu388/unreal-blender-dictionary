# Unreal Engine and Blender - the professional's dictionary
2,817 terms of Unreal Engine 5 and Blender, each with a plain meaning, how professionals use it, where to find it, and how to ask for it.
2138 of them carry an agent part: exact names, the action, a check, the usual mistake. Site: https://skandu388.github.io/unreal-blender-dictionary/

## HOW AN AGENT SHOULD USE IT WITH FEW TOKENS
0. Start with rank A: https://skandu388.github.io/unreal-blender-dictionary/agents/essentials.txt lists only the 515 essential terms (used on almost every high-end game project), grouped by stage. Rank C entries are background (rarely used, or replaced by a newer way).
1. Fetch https://skandu388.github.io/unreal-blender-dictionary/agents/index.txt once (about 94 KB). One line per term: "term | slug | rank" (A essential, B useful for a specific kind of game or task, C reference). Start with rank A; rank C entries are background.
2. Find the term, take its slug, fetch https://skandu388.github.io/unreal-blender-dictionary/agents/t/<slug>.txt (50 to 150 words: plain meaning, action, names, check, mistake, related terms).
3. Do not load the main page (about 5.6 MB): it holds every entry and every picture link.
4. Searching by topic: agents/index.json is a compact list of [term, slug, tool, level, category, has_agent (0/1), aka list, rank]. A word missing from index.txt may be an alias: look in index.json.
5. A human-readable view of one term: https://skandu388.github.io/unreal-blender-dictionary/?q=<term, url-encoded>.

## LISTS
- Essentials (rank A only, by stage), 515 entries: https://skandu388.github.io/unreal-blender-dictionary/agents/essentials.txt
- Recipes (step lists for one job), 36 entries: https://skandu388.github.io/unreal-blender-dictionary/agents/recipes.txt
- Workflows (a whole job from start to end), 7 entries: https://skandu388.github.io/unreal-blender-dictionary/agents/workflows.txt

## LINES IN A TERM FILE
First line: "term [tool, level, Essential|Useful|Reference]". SAME AS: another entry that means the same idea. USE INSTEAD: a newer way that replaces this one.
DO: the action, one sentence. NAMES: exact identifiers (class, node, console variable, operator, menu path), separated by semicolons.
SET: values a source states. VERIFY: how to prove it worked. AVOID: the usual mistake. NEEDS: terms to understand first. ORDER: steps in sequence.
"names checked in: the installed engine" means the names were found in the installed Unreal Engine 5.8 source and plugins.
"names checked in: the manual" means they were found in the Blender 5.2 manual or its bundled Python scripts. "both" means both places.
"no names checked" means a concept entry with no verified identifier.
Entries with no agent part (679 of 2,817) give PLAIN and ASK (a sentence for asking an AI helper or an artist) only.
12 entries are marked "not checked yet": their meaning and names were not compared with an official page or the installed software; treat their names as leads to verify.
