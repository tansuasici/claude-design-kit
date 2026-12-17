# Third-Party Notices

Claude Design Kit is MIT-licensed (see [LICENSE](LICENSE)), **except** for the
files listed under "unslop" below, which are adaptations of a CC BY 4.0 work and
stay under CC BY 4.0.

---

## unslop: CC BY 4.0 (carve-out)

Source: https://github.com/heydamir/unslop
Author: Damir Sokolovsky (@heydamir)
License: Creative Commons Attribution 4.0 International, https://creativecommons.org/licenses/by/4.0/

These files are adapted from unslop and are licensed **CC BY 4.0, not MIT**:

- `agent_docs/slop-signs.md`
- `agent_docs/tokens.md`
- `.claude/skills/slop-audit/SKILL.md`

Changes: condensed, regrouped, and rewritten for this kit's workflow; kit-specific
signs added; motion values reconciled with `agent_docs/motion.md`. Each file ends
with this credit line, which must be kept in copies and adaptations:

> Part of unslop by Damir Sokolovsky (@heydamir), CC BY 4.0. Keep this credit in copies and adaptations.

Also attributed, not carved out: `agent_docs/direction.md` and
`.claude/skills/direction/SKILL.md` paraphrase unslop's five-line direction
(Product, Character, World, Moments, Signature) in the kit's own words.

---

## emilkowalski/skills: MIT

Source: https://github.com/emilkowalski/skills

```
MIT License

Copyright (c) 2026 Emil Kowalski

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

Used in: `agent_docs/motion.md`, `.claude/skills/motion-craft/`, `.claude/skills/motion-review/`, `.claude/skills/stress-ui/`, `.claude/skills/ui-research/`, `.claude/skills/learn-taste/`, `.claude/agents/motion-reviewer.md`, and the touch, layout-shift and theming lines in `agent_docs/interface-guidelines.md` (from `mobile-native`, `fix-layout-shift` and `apple-design`) with the matching `slop-scan.sh` checks. `agent_docs/motion.md` §4, §6, §8 and §9 also draw on `animation-performance`, `interrupt-ui`, `remove-animations`, `choreograph`, `gestures` and `emil-design-eng`. The "Options for one component" section of `.claude/skills/direction/` is adapted from `prototype`.

---

## brand-identity-skill: MIT

Source: https://github.com/fatihaydost/brand-identity-skill

```
MIT License

Copyright (c) 2026 Fatih Aydost

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

Used in: `agent_docs/brand-identity.md`, `.claude/skills/brand-method/`.

---

## taste-skill: MIT

Source: https://github.com/Leonxlnx/taste-skill

```
MIT License

Copyright (c) 2026 Leonxlnx

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

Used in: `agent_docs/direction.md`, `.claude/skills/design-brief/`, `.claude/skills/direction/`.

---

## Web Interface Guidelines: MIT

Source: https://github.com/vercel-labs/web-interface-guidelines (page: https://vercel.com/design/guidelines)

```
MIT License

Copyright (c) 2025 Vercel Labs

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

Used in: `agent_docs/interface-guidelines.md`, `.claude/skills/interface-check/`, `.claude/agents/interface-reviewer.md`. The vercel.com page is paraphrased only; no text is copied from it.

---

## app-store-screenshots: MIT

Source: https://github.com/ParthJadhav/app-store-screenshots (commit `e889033b68f418952cc65ba897fe2b1ec63d1564`)

```
MIT License

Copyright (c) 2026 Parth Jadhav

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

Used in: `.claude/skills/store-screenshots/` (rewritten in the kit's words; sizes
taken from the editor's device table). The editor itself and the Apple product
bezels it ships are **not** bundled: `fetch-editor.sh` downloads them at the
pinned commit into the user's project, together with upstream's LICENSE. Apple's
bezels are under Apple's own terms (mock-ups of apps on Apple platforms only),
not MIT.

---

The MIT notices above are abbreviated to the grant and condition; each license
also includes the standard "AS IS" warranty disclaimer, which applies in full.
