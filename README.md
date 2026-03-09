# Resume

This repository contains the LaTeX source code for my professional resume. The codebase has been **`heavily modified`** from the original [Awesome CV](https://github.com/posquit0/Awesome-CV) template.

## Repository Structure

The project is organized in a modular structure to make formatting and adding content easy:

- `resume.tex`: The main LaTeX file that configures the document and includes the various sections.
- `awesome-cv.cls`: The Awesome CV document class containing the page layout and element styling.
- `resume/`: A directory containing individual `.tex` files for each specific section of the resume:
  - `education.tex`
  - `experience.tex`
  - `projects.tex`
  - `skills.tex`
  - `activities.tex`
  - `awards.tex`
  - `reference.tex`
- `fonts/`: Directory containing fonts required by the Awesome CV template.

## Prerequisites

To compile the LaTeX code into a PDF locally, you will need a TeX distribution installed on your system. 

- **Windows**: [MiKTeX](https://miktex.org/) or [TeX Live](https://www.tug.org/texlive/)
- **macOS**: [MacTeX](https://www.tug.org/mactex/)
- **Linux**: TeX Live (e.g., `sudo apt install texlive-full` on Ubuntu/Debian)

*Note: You must use the **XeLaTeX** compiler, as the Awesome CV template requires it to properly render custom fonts.*

## Building the PDF

To generate the document, open your terminal (or command prompt), navigate to the root directory of this project, and run the following command:

```bash
xelatex resume.tex
```

This will produce the compiled `resume.pdf` file. 

*(Tip: In some cases, you might need to run the command twice to ensure all document layouts and styling are correctly aligned.)*

## License

This project is built upon the [Awesome CV](https://github.com/posquit0/Awesome-CV) template, which is released under the MIT License.
