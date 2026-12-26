# The 90-second README test

Read in order. At each checkpoint, note what a judge could learn without
asking the author. Cite the relevant heading or line and suggest the smallest
useful change. Treat these times as a reading budget.

## 0–10 seconds — Why should I care?

Look for one line naming the user, the problem, and a concrete outcome.
“An AI-powered platform” needs a result. Try a hook like “Campus volunteers
turn a photo of a lost item into a searchable listing in one tap.”
Use only claims the repository supports.

## 10–25 seconds — Can I see it?

Look above the fold, before setup or long backstory, for a labeled live demo
or short video link. A screenshot with the first action and expected result
helps if Wi-Fi fails. Flag placeholders, missing local media, or undocumented
access requirements. Keep external link availability unverified.

## 25–45 seconds — What did the team build?

Check for a readable architecture or flow diagram. A small text diagram works.

```text
Photo -> Upload form -> Tagging service -> Search index -> Results
```

Compare each step with actual imports, routes, manifests, and storage.
Name the real stack and distinguish a mock, an external API, and team-built
logic. Suggest labeling any simulated step directly in the diagram.

## 45–75 seconds — Can I reproduce the happy path?

Read the copy-paste setup as if starting in a fresh terminal. Check runtime
version, working directory, package manager and lockfile, install command,
example config, migrations or seed data if needed, and the launch command.
Compare scripts with the actual manifest. Look for a port or entry point,
one sample input, and the expected output. If a command disagrees with code,
cite both lines and suggest the exact command supported by the project.

## 75–90 seconds — Where does the prototype end?

Look for honest limitations, demo data assumptions, quotas, offline behavior,
and a short roadmap. Ask for one known limit paired with a specific next
step. For example, “Search currently covers the sample campus. Next we’ll
add a campus selector and test results across two campuses.”
