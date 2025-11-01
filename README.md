# My Resume - SINA MORIDA

A professional LaTeX-based curriculum vitae showcasing my expertise in Mathematics, Data Science, and Artificial Intelligence.

## 📄 About

This repository contains the LaTeX source code for my resume. The document is professionally formatted using modern LaTeX packages and includes:

- Contact information and professional links
- Educational background at Ferdowsi University of Mashhad
- Professional experience in AI and Data Science
- Teaching experience and academic contributions
- Technical skills in programming and data analysis
- Relevant projects and certifications

## 🛠️ Prerequisites

To compile this LaTeX document, you need:

- **TeX Distribution**: [TeX Live](https://www.tug.org/texlive/) or [MiKTeX](https://miktex.org/)
- **Required LaTeX Packages**:
  - geometry
  - titlesec
  - tabularx
  - xcolor
  - enumitem
  - fontawesome5
  - hyperref
  - paracol
  - and other standard packages

## 📦 Installation

### Install TeX Live (Linux)

```bash
sudo apt-get update
sudo apt-get install texlive-full
```

### Install Required Packages

Most packages come with TeX Live distributions. If you encounter missing packages:

```bash
sudo apt-get install texlive-fonts-recommended texlive-latex-extra texlive-fonts-extra
```

## 🚀 Compilation

To compile the resume to PDF:

```bash
pdflatex main.tex
pdflatex main.tex  # Run twice for proper cross-references
```

Or use your preferred LaTeX editor (TeXShop, TeXstudio, Overleaf, etc.).

## 📝 Customization

To customize this resume for your own use:

1. Edit the header information (name, contact details) in the `header` environment
2. Update sections in the document body (Education, Experience, etc.)
3. Modify colors by changing the `primaryColor` RGB values
4. Adjust spacing and formatting in the preamble

## 📁 File Structure

```
my-resume/
├── main.tex          # Main LaTeX source file
├── README.md         # This file
└── main.pdf          # Compiled PDF output (generated)
```

## 📄 Output

The compiled PDF is a professional 3-page resume suitable for:
- Job applications
- Academic positions
- Research opportunities
- Professional networking

## 🎨 Features

- Clean, modern design
- Responsive two-column layout
- FontAwesome icons for visual elements
- Hyperlinked contact information
- Proper page numbering
- Print-ready formatting

## 📝 License

This resume template is provided for personal use. Feel free to use it as inspiration for your own resume.

## 👤 Contact

- **Email**: sinamorida@yahoo.com
- **LinkedIn**: [sina-morida](https://linkedin.com/in/sina-morida-1607b4332)
- **GitHub**: [sinamorida](https://github.com/sinamorida)

---

**Last Updated**: March 2025
