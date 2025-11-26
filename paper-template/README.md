# Paper Writing Template

Template untuk penulisan paper akademik menggunakan LaTeX dengan format IEEE.

## Struktur Folder

```
paper-template/
├── main.tex              # File utama LaTeX
├── sections/             # Folder untuk section-section paper
│   ├── introduction.tex
│   ├── related-work.tex
│   ├── methodology.tex
│   ├── results.tex
│   └── conclusion.tex
├── bibliography/         # Folder untuk referensi
│   └── references.bib
└── figures/             # Folder untuk gambar/diagram
```

## Cara Menggunakan

### 1. Compile Paper
- Buka `main.tex` di VS Code
- Tekan `Ctrl+Alt+B` (atau `Cmd+Alt+B` di Mac) untuk build
- PDF akan dibuat otomatis saat save (auto-build enabled)

### 2. Preview PDF
- Tekan `Ctrl+Alt+V` untuk preview PDF di tab baru
- Atau klik icon "View LaTeX PDF" di toolbar

### 3. Menambahkan Referensi
- Edit file `bibliography/references.bib`
- Gunakan format BibTeX sesuai tipe referensi:
  - `@article` untuk jurnal
  - `@inproceedings` untuk conference
  - `@book` untuk buku
  - `@misc` untuk website/online resource
- Cite dalam teks menggunakan `\cite{referencekey}`

### 4. Menambahkan Gambar
- Letakkan file gambar di folder `figures/`
- Gunakan format: PNG, JPG, atau PDF
- Include dalam LaTeX:
  ```latex
  \begin{figure}[htbp]
  \centerline{\includegraphics[width=0.48\textwidth]{figures/namafile.png}}
  \caption{Caption gambar.}
  \label{fig:labelgambar}
  \end{figure}
  ```

### 5. Grammar & Spell Check
- LTeX akan otomatis memeriksa grammar dan spelling
- Garis kuning/merah menunjukkan error/warning
- Klik kanan untuk melihat saran perbaikan

## Keyboard Shortcuts

- `Ctrl+Alt+B`: Build LaTeX
- `Ctrl+Alt+V`: View PDF
- `Ctrl+Alt+C`: Clean auxiliary files
- `Ctrl+Alt+J`: Jump to PDF location (SyncTeX)

## Tips

1. **Auto-save**: File akan auto-compile saat save
2. **Clean Build**: Gunakan `Ctrl+Alt+C` untuk membersihkan file auxiliary
3. **Citations**: Gunakan Google Scholar atau IEEE Xplore untuk mendapatkan BibTeX
4. **Figures**: Gunakan vector graphics (PDF) untuk kualitas terbaik
5. **Dictionary**: Tambahkan istilah teknis ke `.vscode/academic-dictionary.txt`

## Format Paper Lainnya

Untuk menggunakan format publisher lain, ganti template di `main.tex`:

### Springer LNCS
```latex
\documentclass{llncs}
```

### ACM
```latex
\documentclass[sigconf]{acmart}
```

### Elsevier
```latex
\documentclass[review]{elsarticle}
```

## Resources

- [IEEE Author Center](https://ieeeauthorcenter.ieee.org/)
- [LaTeX Wikibooks](https://en.wikibooks.org/wiki/LaTeX)
- [Overleaf Documentation](https://www.overleaf.com/learn)
