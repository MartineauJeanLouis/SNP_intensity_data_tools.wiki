# Installation instructions for the Wiki package

This package is prepared for the GitHub Wiki attached to:

`MartineauJeanLouis/SNP_intensity_data_tools`

It contains:

- `Home.md` — cleaned, GitHub-ready Wiki content
- `images/` — Figures 1–5 and 7 with filenames already matched to `Home.md`

## Command-line installation

Create the first Wiki page from GitHub's web interface if the Wiki has never been initialized.

Then clone the Wiki:

```bash
git clone https://github.com/MartineauJeanLouis/SNP_intensity_data_tools.wiki.git
cd SNP_intensity_data_tools.wiki
```

Copy `Home.md` and the complete `images` directory from this package into the cloned directory.

Check the files:

```bash
git status
```

Commit and push:

```bash
git add Home.md images/
git commit -m "Add SNP Intensity Data Tools technical Wiki"
git push
```

The figures use relative paths such as:

```markdown
![Figure 1 — Software Architecture](images/Figure_1_Software_Architecture.png)
```

No HTML image tags or editor-only comments are required.

## Results section

The Results and Demonstration section intentionally contains no invented benchmark values or generated execution screenshots. Add real execution evidence there when it is available.
