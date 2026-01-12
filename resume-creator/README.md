# Resume Builder Skill

**Version:** 1.0.0  
**Author:** Based on Tech Interview Handbook & Jake's Resume Template  
**License:** MIT

## Quick Start

This skill creates professional, ATS-optimized resumes using LaTeX. It follows industry best practices and generates both LaTeX source and compiled PDFs.

### Basic Usage

1. **Read the skill documentation:**
   ```
   view /path/to/resume-builder-skill/SKILL.md
   ```

2. **Review the template:**
   ```
   view /path/to/resume-builder-skill/TEMPLATE.tex
   ```

3. **Create a resume:**
   - Gather user information
   - Apply quantification to all bullets
   - Use TEMPLATE.tex as base
   - Compile to PDF with pdflatex
   - Deliver both .tex and .pdf

### File Structure

```
resume-builder-skill/
├── README.md               # This file
├── SKILL.md               # Main skill documentation
├── TEMPLATE.tex           # Jake Ryan LaTeX template
├── BEST_PRACTICES.md      # Tech Interview Handbook guide
├── EXAMPLES.md            # Before/after patterns
└── QUICKSTART.md          # Step-by-step walkthrough
```

## What This Skill Does

✅ Creates ATS-optimized resumes with single-column layout  
✅ Applies quantification (metrics) to all achievements  
✅ Generates both LaTeX source (.tex) and PDF files  
✅ Follows Tech Interview Handbook best practices  
✅ Ensures text-highlightable PDFs for ATS compatibility  
✅ Includes project links (Github/Demo) when available  
✅ Creates targeted variants (SWE, ML, etc.)  

## Core Principles

1. **Quantifiable Achievements** - Every bullet includes measurable impact
2. **ATS Optimization** - Single-column, standard fonts, keyword-rich
3. **Strategic Marketing** - Shows value and impact, not just responsibilities

## Key Features

### LaTeX Template
- Based on popular Jake Ryan template
- Single-column, ATS-friendly layout
- Clean, professional formatting
- Optimized margins and spacing

### Content Strategy
- PAR Method (Problem-Action-Result)
- Strong action verbs by category
- Quantification guidelines
- Professional summary templates

### Quality Assurance
- Comprehensive checklists
- Before/after examples
- Common anti-patterns to avoid
- ATS compatibility verification

## Workflow Overview

```
1. User provides resume content
2. Read SKILL.md for guidelines
3. Read BEST_PRACTICES.md for latest tips
4. Apply TEMPLATE.tex structure
5. Quantify all achievements
6. Add project links (if available)
7. Compile: pdflatex -interaction=nonstopmode resume.tex
8. Copy .tex and .pdf to /mnt/user-data/outputs/
9. Present files to user
```

## Creating Resume Variants

The skill supports creating targeted variants:

**SWE Variant:**
- Focus: Full-stack, production systems, user-facing features
- Remove: Heavy ML/research content

**ML/AI Variant:**
- Focus: Research, model development, data pipelines
- Remove: Pure frontend work

**Requirements for All Variants:**
- Single page length
- Maximum 2 bullets per item
- Original content only (no fabrication)
- Both .tex and .pdf generated

## Files in This Skill

### SKILL.md
Main documentation covering:
- When to use this skill
- Core principles and rules
- Step-by-step process
- Content strategy (PAR method)
- ATS optimization
- Quantification guidelines
- Quality checklists

### TEMPLATE.tex
LaTeX template with:
- Standard document structure
- Custom commands for resume sections
- ATS-optimized formatting
- Placeholder text and examples

### BEST_PRACTICES.md
Comprehensive guide from Tech Interview Handbook:
- ATS optimization strategies
- Keyword placement techniques
- Professional summary templates
- Common mistakes to avoid
- Testing and validation methods

### EXAMPLES.md
Before/after examples including:
- Bullet point transformations
- Project description patterns
- Professional summary templates
- Skills section organization
- Anti-patterns to avoid

### QUICKSTART.md
Step-by-step walkthrough with:
- Complete example workflow
- Sample resume creation
- Variant generation process
- Troubleshooting tips

## Success Criteria

A successfully created resume:
- ✅ Passes ATS screening (text highlightable, single-column)
- ✅ Grabs recruiter attention in 6 seconds
- ✅ Shows quantifiable impact (80%+ bullets with metrics)
- ✅ Fits on one page (for early career)
- ✅ Compiles cleanly to professional PDF
- ✅ Both .tex and .pdf delivered to user

## Best Practices

### Content
- Start every bullet with strong action verb
- Include metrics in 80%+ of bullets
- Use specific technologies, not generic terms
- Show impact, not just responsibilities

### Formatting
- Single-column layout (critical for ATS)
- Standard fonts (Computer Modern)
- Consistent date formatting
- Adequate white space
- One page for early career

### Technical
- Compile with: `pdflatex -interaction=nonstopmode`
- Test PDF text highlightability
- Verify all hyperlinks work
- Check for LaTeX compilation errors

## Common Use Cases

### Case 1: New Resume from Scratch
User has: Personal info, education, experiences, projects, skills  
Process: Apply template, quantify achievements, compile, deliver

### Case 2: Resume Improvement
User has: Existing resume PDF  
Process: Extract content, enhance bullets with metrics, reformat with template

### Case 3: Targeted Variants
User has: Base resume  
Process: Create SWE and ML variants, remove non-relevant sections, maintain 2 bullets max

### Case 4: Quick Updates
User has: Existing .tex file, new experience to add  
Process: Add new section, quantify achievements, recompile

## Troubleshooting

### LaTeX won't compile
- Check for unescaped special characters (&, %, $)
- Verify all \begin{} have matching \end{}
- Look for unclosed braces {}

### PDF too long (>1 page)
- Reduce bullets to 2 per item
- Remove less impactful projects
- Shorten professional summary
- Check spacing commands

### Links not working
- Verify full URLs with https://
- Check \href{url}{text} syntax
- Test in PDF viewer

## Additional Resources

- **Tech Interview Handbook:** https://www.techinterviewhandbook.org/resume/
- **Resume Review Portal:** https://app.techinterviewhandbook.org/resumes
- **ATS Testing Tools:** Resume Worded, Jobscan
- **LaTeX Help:** Overleaf documentation

## Version History

**1.0.0** (Current)
- Initial release
- Jake Ryan template integration
- Tech Interview Handbook best practices
- Comprehensive examples and patterns
- Multi-variant support

## Contributing

To improve this skill:
1. Add new examples to EXAMPLES.md
2. Update best practices in BEST_PRACTICES.md
3. Enhance templates in TEMPLATE.tex
4. Document edge cases in QUICKSTART.md

## License

MIT License - Based on Jake Gutierrez's resume template (https://github.com/sb2nov/resume)

---

**Remember:** A resume is a strategic marketing document. Every word should demonstrate value, every bullet should show impact, and every metric should prove results.
