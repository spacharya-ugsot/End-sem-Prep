# End-Semester Practice Questions

HTML and CSS practice questions for end-semester exam preparation, along with reference output screenshots.

- **Online Questions Page:** [End-Semester Practice Questions](https://spacharya-ugsot.github.io/End-sem-Prep/)
- **Source Markdown:** [practice-questions.md](practice-questions.md)

## Questions Overview

| # | Question | Key Topics | Expected Output |
|---|---|---|---|
| Q1 | [Mid-Semester Marks Report](practice-questions.md#q1-mid-semester-marks-report-table) | Semantic HTML tables (`caption`, `thead`, `tbody`, `tfoot`, `th`, `rowspan`, `colspan`) and CSS table borders, padding, and alignment | [screenshots/q01.png](screenshots/q01.png) |
| Q2 | [Job Application Form](practice-questions.md#q2-job-application-form-forms--validation) | Linked `<label>` elements, HTML5 input types & validation (`minlength`, `pattern`, `min`/`max`, `url`, `.pdf` file upload, `textarea`), `<fieldset>`/`<legend>` radio & checkbox groups, submit/reset buttons | [screenshots/q02.png](screenshots/q02.png) |
| Q3 | [Masala Chai Recipe](practice-questions.md#q3-masala-chai-recipe-lists--image) | Images (`src`, `width`, `height`, `alt`), unordered and nested lists (`ul`), ordered lists (`ol` with lowercase Roman numerals), and description lists (`dl`) | [screenshots/q03.png](screenshots/q03.png) |
| Q4 | [Sunrise College One-Page Site](practice-questions.md#q4-sunrise-college-one-page-site-anchor-tags) | Semantic `<nav>` and `<section>` tags, in-page anchor navigation (`#id`), external links (`target="_blank"`, `rel`), file download links, `mailto:`, and `tel:` links | [screenshots/q04.png](screenshots/q04.png) |
| Q5 | [Travel Gallery](practice-questions.md#q5-travel-gallery-images-figures--semantic-layout) | Semantic layout (`header`, `main`, `footer`), `<figure>` and `<figcaption>`, linked thumbnail images opening larger versions in new tabs, and HTML entities | [screenshots/q05.png](screenshots/q05.png) |
| Q6 | [Tech Fest Registration](practice-questions.md#q6-tech-fest-registration-more-form-controls) | Pattern & placeholder validation, number/time/range inputs, `<datalist>` suggestions, `<select>` with `<optgroup>`, `<fieldset>`/`<legend>` radio buttons, `<textarea>`, and submit/reset buttons | [screenshots/q06.png](screenshots/q06.png) |

## Repository Structure

```text
.
├── index.html              # Redirects to practice-questions.html for GitHub Pages
├── practice-questions.md   # Practice question statements and task requirements
├── screenshots/
│   ├── q01.png             # Expected rendered output for Q1
│   ├── q02.png             # Expected rendered output for Q2
│   ├── q03.png             # Expected rendered output for Q3
│   ├── q04.png             # Expected rendered output for Q4
│   ├── q05.png             # Expected rendered output for Q5
│   └── q06.png             # Expected rendered output for Q6
├── .gitignore              # Whitelists published files and keeps local solutions untracked
└── README.md               # Repository overview and guide
```

## How to Practice

1. Read the requirements for each question in [practice-questions.md](practice-questions.md) (or open the [GitHub Pages site](https://spacharya-ugsot.github.io/End-sem-Prep/)).
2. Clone the repository if you want to test locally:

   ```bash
   git clone https://github.com/spacharya-ugsot/End-sem-Prep.git
   cd End-sem-Prep
   ```

3. Build your HTML/CSS solution in a local file and open it in a browser to compare your layout and behavior against the target screenshots in `screenshots/`.

> **Note:** By default, [`.gitignore`](.gitignore) ignores other files added to the repository root so local practice solutions and notes stay untracked.
