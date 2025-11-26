# Academic Writing Workflow Guide

Panduan workflow untuk menulis paper akademik menggunakan VS Code.

## Setup Awal

### 1. Install LaTeX Distribution

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install texlive-full
```

**Mac:**
```bash
brew install --cask mactex
```

**Windows:**
Download dan install [MiKTeX](https://miktex.org/) atau [TeX Live](https://www.tug.org/texlive/)

### 2. Verifikasi Instalasi

```bash
pdflatex --version
bibtex --version
```

## Workflow Menulis Paper

### Phase 1: Persiapan (1-2 hari)

1. **Literature Review**
   - Cari paper relevan di Google Scholar, IEEE Xplore, ACM Digital Library
   - Export BibTeX citations ke `bibliography/references.bib`
   - Baca dan buat catatan untuk related work

2. **Outline Structure**
   - Buat outline di setiap section file
   - Tentukan story flow paper
   - Identifikasi gambar/tabel yang dibutuhkan

### Phase 2: Drafting (1-2 minggu)

1. **Introduction** (sections/introduction.tex)
   - Problem statement
   - Motivation
   - Contributions
   - Paper organization

2. **Related Work** (sections/related-work.tex)
   - Survey existing approaches
   - Identify gaps
   - Position your work

3. **Methodology** (sections/methodology.tex)
   - System architecture
   - Algorithm/approach
   - Implementation details

4. **Results** (sections/results.tex)
   - Experimental setup
   - Results & analysis
   - Comparison with baselines

5. **Conclusion** (sections/conclusion.tex)
   - Summary of contributions
   - Key findings
   - Future work

### Phase 3: Refinement (3-5 hari)

1. **Content Review**
   - Check logical flow
   - Verify all claims are supported
   - Ensure consistency in terminology

2. **Grammar & Style**
   - Run LTeX grammar check (garis kuning di VS Code)
   - Fix spelling errors
   - Improve sentence structure

3. **Formatting**
   - Check figure/table quality
   - Verify citations format
   - Ensure IEEE style compliance

4. **Proofreading**
   - Read paper aloud
   - Get feedback from colleagues
   - Multiple revision passes

## Tips Produktivitas

### 1. Version Control
```bash
cd paper-template
git init
git add .
git commit -m "Initial draft"
```

### 2. Daily Writing Habit
- Set target: 500-1000 words/day
- Write at the same time setiap hari
- Focus on getting ideas out first, edit later

### 3. Manage References
- Gunakan Zotero atau Mendeley untuk manage bibliography
- Export ke BibTeX regularly
- Organize papers by topic/category

### 4. Collaboration
- Use Git untuk version control
- Overleaf untuk collaborative editing
- Regular sync meetings dengan co-authors

## Common Issues & Solutions

### Issue: PDF tidak update setelah compile
**Solution:** 
```bash
# Clean auxiliary files
Ctrl+Alt+C
# Rebuild
Ctrl+Alt+B
```

### Issue: Bibliography tidak muncul
**Solution:**
- Pastikan ada `\cite{}` command di dokumen
- Run full compile: pdflatex → bibtex → pdflatex → pdflatex
- Recipe "pdflatex -> bibtex -> pdflatex*2" sudah dikonfigurasikan

### Issue: Gambar tidak muncul
**Solution:**
- Check file path: `figures/namafile.png`
- Supported formats: PNG, JPG, PDF
- Gunakan relative path from main.tex

### Issue: Grammar check terlalu strict
**Solution:**
```json
// Tambahkan di .vscode/settings.json
"ltex.disabledRules": {
  "en-US": ["MORFOLOGIK_RULE_EN_US"]
}
```

## Submission Checklist

### Pre-submission

- [ ] Abstract ≤ 250 words
- [ ] Keywords specified
- [ ] All figures have captions
- [ ] All tables have captions
- [ ] All references cited in text
- [ ] Author information complete
- [ ] Acknowledgments included
- [ ] Page limit met (typically 6-8 pages)

### Format Check

- [ ] IEEE template used correctly
- [ ] Margins correct
- [ ] Font size correct (10pt for IEEE)
- [ ] Column formatting (2-column)
- [ ] References formatted correctly
- [ ] Figures high resolution (300 DPI minimum)

### Content Check

- [ ] No typos or grammatical errors
- [ ] Consistent terminology
- [ ] All acronyms defined on first use
- [ ] Equations numbered correctly
- [ ] Citations formatted correctly
- [ ] Future work discussed

### Final Steps

- [ ] Generate final PDF
- [ ] Check PDF in different viewers
- [ ] Verify file size < submission limit
- [ ] Create supplementary materials if needed
- [ ] Upload to submission system
- [ ] Get confirmation email

## Resources

### Academic Search
- [Google Scholar](https://scholar.google.com/)
- [IEEE Xplore](https://ieeexplore.ieee.org/)
- [ACM Digital Library](https://dl.acm.org/)
- [arXiv](https://arxiv.org/)
- [Semantic Scholar](https://www.semanticscholar.org/)

### Writing Tools
- [Grammarly](https://www.grammarly.com/)
- [Hemingway Editor](https://hemingwayapp.com/)
- [Academic Phrasebank](https://www.phrasebank.manchester.ac.uk/)

### LaTeX Resources
- [Overleaf Learn](https://www.overleaf.com/learn)
- [LaTeX Wikibook](https://en.wikibooks.org/wiki/LaTeX)
- [Detexify](http://detexify.kirelabs.org/classify.html) - Find LaTeX symbols by drawing

### Reference Management
- [Zotero](https://www.zotero.org/)
- [Mendeley](https://www.mendeley.com/)
- [JabRef](https://www.jabref.org/)

### Figure Tools
- [draw.io](https://app.diagrams.net/)
- [Inkscape](https://inkscape.org/)
- [TikZ](https://tikz.dev/) - LaTeX graphics
- [Matplotlib](https://matplotlib.org/) - Python plotting
