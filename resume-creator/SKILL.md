---
name: resume-builder
description: Professional resume creation using LaTeX with ATS optimization, quantifiable achievements, and industry best practices. Generates both LaTeX source and compiled PDF with maximum readability for Applicant Tracking Systems.
<<<<<<< HEAD
=======
version: 1.0.0
author: Based on Tech Interview Handbook & Jake's Resume Template
>>>>>>> 78bd9bb (add resume creator tool)
---

# Resume Builder Skill

## Overview

<<<<<<< HEAD
This skill creates professional, ATS-optimized resumes using LaTeX based on the
Jake Ryan template. It follows industry best practices from Tech Interview
Handbook and generates both LaTeX source files and compiled PDFs.
=======
This skill creates professional, ATS-optimized resumes using LaTeX based on the Jake Ryan template. It follows industry best practices from Tech Interview Handbook and generates both LaTeX source files and compiled PDFs.
>>>>>>> 78bd9bb (add resume creator tool)

## When to Use This Skill

Use this skill when you need to:
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Create a professional resume from scratch
- Improve an existing resume with quantifiable achievements
- Generate targeted resume variants (e.g., SWE vs ML focus)
- Ensure ATS (Applicant Tracking System) compatibility
- Format resumes following FAANG hiring standards

## Core Principles

### The Three Pillars
<<<<<<< HEAD

1. **Quantifiable Achievements** - Every bullet point should include measurable
   impact
=======
1. **Quantifiable Achievements** - Every bullet point should include measurable impact
>>>>>>> 78bd9bb (add resume creator tool)
2. **ATS Optimization** - Single-column layout, standard fonts, keyword-rich
3. **Strategic Marketing** - Show impact, not just responsibilities

### Critical Rules
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- **Always generate BOTH .tex and .pdf files**
- **Maximum 2 bullets per experience/project** unless specifically requested
- **Use original content** - never fabricate achievements
- **Single page** for early career (<5 years experience)
- **PDF compiled from LaTeX** for text highlightability

## Step-by-Step Process

### Step 1: Gather Information

Before creating a resume, collect:

**Personal Information:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Full name
- Phone number
- Email (professional format: firstname.lastname@domain.com)
- LinkedIn URL
- GitHub URL
- Location (optional)

**Education:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Institution name and location
- Degree, major, minor (if applicable)
- GPA (if 3.5+)
- Graduation date
- Relevant coursework (3-5 courses max)

**Experience:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Company name and location
- Job title
- Employment dates
- 2-3 bullet points per position with quantifiable results

**Projects:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Project name
- Technologies used
- GitHub repository URL
- Live demo URL
- 1-2 bullet points with metrics (users, performance, impact)

**Skills:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Programming languages
- Frameworks and libraries
- Databases
- Tools and technologies
- Specializations

### Step 2: Apply Content Strategy

For every bullet point, use the **PAR Method**:
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- **P**roblem: What challenge existed?
- **A**ction: What did you do?
- **R**esult: What quantifiable outcome occurred?

**Formula:** Action Verb + Technical Task + Quantifiable Result

**Examples:**

<<<<<<< HEAD
❌ Bad: "Developed a web application" ✅ Good: "Built Flask web application
reducing API response time by 40% for 10,000+ monthly users"

❌ Bad: "Worked on monitoring system" ✅ Good: "Architected Kubernetes
monitoring system for 112+ websites, reducing incident detection from 2 hours to
5 minutes"
=======
❌ Bad: "Developed a web application"
✅ Good: "Built Flask web application reducing API response time by 40% for 10,000+ monthly users"

❌ Bad: "Worked on monitoring system"
✅ Good: "Architected Kubernetes monitoring system for 112+ websites, reducing incident detection from 2 hours to 5 minutes"
>>>>>>> 78bd9bb (add resume creator tool)

### Step 3: Optimize for ATS

**Format Requirements:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Single-column layout (CRITICAL for ATS)
- Standard fonts (included in template)
- No graphics, images, or photos
- No tables for main content
- No multi-column layouts
<<<<<<< HEAD
- Section headers must be clear: Education, Experience, Projects, Technical
  Skills

**Keyword Strategy:**

=======
- Section headers must be clear: Education, Experience, Projects, Technical Skills

**Keyword Strategy:**
>>>>>>> 78bd9bb (add resume creator tool)
1. Read target job description 3 times
2. Extract technical keywords (languages, frameworks, tools, methodologies)
3. Include both acronyms AND full phrases (e.g., "ML" and "Machine Learning")
4. Place keywords in:
   - Professional Summary (highest ATS weight)
   - Skills Section (exact job description terminology)
   - Experience descriptions (woven into achievements)

### Step 4: Create LaTeX File

Use the template structure from `TEMPLATE.tex`. Key sections in order:

1. **Header** - Name and contact information
<<<<<<< HEAD
2. **Professional Summary** (optional but recommended) - 3-4 sentences, <50
   words
=======
2. **Professional Summary** (optional but recommended) - 3-4 sentences, <50 words
>>>>>>> 78bd9bb (add resume creator tool)
3. **Education** - Reverse chronological order
4. **Experience** - Reverse chronological, 2-3 bullets each
5. **Projects** - Most impressive first, include GitHub/Demo links
6. **Technical Skills** - Grouped by category

**Project Header Format:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
```latex
\resumeProjectHeading
    {\textbf{Project Name} $|$ \emph{Tech Stack} $|$ \href{github-url}{\underline{Github}} $|$ \href{demo-url}{\underline{Demo}}}{Year}
```

### Step 5: Compile to PDF

Always compile using pdflatex:

```bash
pdflatex -interaction=nonstopmode resume.tex
```

This ensures:
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Text is highlightable (ATS requirement)
- Professional formatting is preserved
- Hyperlinks are functional

### Step 6: Output Files

Always provide to user:
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
1. **[name]_resume.tex** - LaTeX source file
2. **[name]_resume.pdf** - Compiled PDF
3. Copy both to `/mnt/user-data/outputs/`
4. Use `present_files` tool to share with user

## Creating Resume Variants

For targeted applications, create variants by:

**SWE Variant:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Focus on: Full-stack development, production systems, TypeScript/React
- Remove: Heavy ML/research content
- Emphasize: System design, scalability, user-facing features

**ML/AI Variant:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Focus on: Research, model development, data pipelines
- Remove: Pure frontend work
- Emphasize: Frameworks (PyTorch, TensorFlow), research papers, metrics

**Each Variant Must:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Fit on single page
- Have unique filename (e.g., `resume_swe.tex`, `resume_ml.tex`)
- Maintain 2 bullets max per item
- Use only original user content

## Quantification Guidelines

### Types of Metrics to Include

**Performance Improvements:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- "Reduced latency by 200ms"
- "Improved page load time from 3.2s to 0.8s"
- "Decreased API response time by 40%"

**Scale:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- "Serving 1M+ users"
- "Processing 50,000+ requests/day"
- "Monitoring 112+ websites"

**Business Impact:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- "Reduced incident detection from 2 hours to 5 minutes"
- "Improved uptime by 15%"
- "Saved $50K/year in infrastructure costs"

**Code Quality:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- "Reduced runtime errors by 25%"
- "Improved test coverage from 60% to 95%"
- "Decreased production exceptions by 40%"

**User Engagement:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- "Increased user retention by 30%"
- "Achieved 1,000+ active users"
- "Garnered 4.7/5 rating with 836+ reviews"

### When Metrics Aren't Available

If user doesn't have exact numbers:
<<<<<<< HEAD

1. Ask clarifying questions to help them estimate
2. Use comparative statements ("significantly improved", "substantially
   reduced")
=======
1. Ask clarifying questions to help them estimate
2. Use comparative statements ("significantly improved", "substantially reduced")
>>>>>>> 78bd9bb (add resume creator tool)
3. Focus on scope ("team of 5", "across 3 departments")
4. **Never fabricate numbers**

## Action Verbs by Category

**Development:**
<<<<<<< HEAD

- Engineered, Architected, Implemented, Built, Designed, Developed, Programmed

**Optimization:**

- Streamlined, Optimized, Enhanced, Improved, Accelerated, Refactored

**Leadership:**

- Led, Mentored, Spearheaded, Coordinated, Directed, Managed

**Analysis:**

- Analyzed, Evaluated, Assessed, Investigated, Researched

**Innovation:**

- Pioneered, Innovated, Transformed, Created, Launched

**Collaboration:**

=======
- Engineered, Architected, Implemented, Built, Designed, Developed, Programmed

**Optimization:**
- Streamlined, Optimized, Enhanced, Improved, Accelerated, Refactored

**Leadership:**
- Led, Mentored, Spearheaded, Coordinated, Directed, Managed

**Analysis:**
- Analyzed, Evaluated, Assessed, Investigated, Researched

**Innovation:**
- Pioneered, Innovated, Transformed, Created, Launched

**Collaboration:**
>>>>>>> 78bd9bb (add resume creator tool)
- Collaborated, Partnered, Coordinated, Facilitated

## Professional Summary Template

**Structure (3-4 sentences, <50 words):**

```
[Your Role/Level] with [X years/internships] in [specializations]. 
[Key achievement with metric]. 
[Notable accomplishment or publication]. 
Proficient in [top 3-5 technologies].
```

**Example:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
```
Computer Science & Applied Mathematics student at William & Mary with expertise 
in AI/ML, full-stack development, and distributed systems. Architected Kubernetes 
monitoring system reducing incident detection time from hours to minutes. Published 
20,000-word technical article garnering 836+ claps. Proficient in Python, 
TypeScript, React, PyTorch, and Docker.
```

## Common Mistakes to Avoid

### Content Mistakes
<<<<<<< HEAD

❌ Listing responsibilities without impact ❌ Vague statements ("worked on",
"helped with") ❌ Missing project context or complexity ❌ No quantifiable
results ❌ Generic descriptions that could apply to anyone

### Formatting Mistakes

❌ Multi-column layouts (breaks ATS) ❌ Graphics, photos, or decorative elements
❌ Tables for experience section ❌ Inconsistent date formats ❌ Personal
information (age, photo, marital status) ❌ Fancy fonts or colors

### Technical Mistakes

❌ PDF not text-highlightable ❌ Hidden keywords in white text ❌ Missing both
acronym and full form ❌ Not tailoring to job description ❌ Skills section
doesn't match job requirements
=======
❌ Listing responsibilities without impact
❌ Vague statements ("worked on", "helped with")
❌ Missing project context or complexity
❌ No quantifiable results
❌ Generic descriptions that could apply to anyone

### Formatting Mistakes
❌ Multi-column layouts (breaks ATS)
❌ Graphics, photos, or decorative elements
❌ Tables for experience section
❌ Inconsistent date formats
❌ Personal information (age, photo, marital status)
❌ Fancy fonts or colors

### Technical Mistakes
❌ PDF not text-highlightable
❌ Hidden keywords in white text
❌ Missing both acronym and full form
❌ Not tailoring to job description
❌ Skills section doesn't match job requirements
>>>>>>> 78bd9bb (add resume creator tool)

## Quality Checklist

Before delivering resume, verify:

**Content:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- [ ] Every bullet starts with strong action verb
- [ ] 80%+ bullets include quantifiable metrics
- [ ] Technical keywords match typical job descriptions
- [ ] Projects explain impact, not just features
- [ ] No spelling or grammar errors
- [ ] Maximum 2 bullets per item (unless specified)

**ATS Optimization:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- [ ] PDF generated from LaTeX (text highlightable)
- [ ] Single-column layout throughout
- [ ] Standard fonts (Computer Modern from template)
- [ ] No graphics, images, or tables in main content
- [ ] Both acronyms and full terms included

**Format:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- [ ] Reverse chronological order
- [ ] Consistent date formatting
- [ ] Clear section headers
- [ ] Adequate white space
- [ ] Fits on one page (early career)
- [ ] Contact info at top with working hyperlinks

**Technical:**
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- [ ] Both .tex and .pdf files created
- [ ] Files copied to /mnt/user-data/outputs/
- [ ] Files presented to user with present_files tool
- [ ] PDF compiles without errors
- [ ] All hyperlinks functional

## Workflow Example

```
1. User provides: resume content or requests improvement
2. Read TEMPLATE.tex to understand structure
3. Read BEST_PRACTICES.md for latest guidelines
4. Create LaTeX file with user's content
5. Apply quantification to all bullets
6. Add project links (Github/Demo) if available
7. Compile: pdflatex -interaction=nonstopmode resume.tex
8. Copy both .tex and .pdf to /mnt/user-data/outputs/
9. Present files to user
10. If variants requested: repeat for each variant with different focus
```

## Files in This Skill

- **SKILL.md** (this file) - Main skill documentation
- **TEMPLATE.tex** - Jake Ryan LaTeX resume template
<<<<<<< HEAD
- **BEST_PRACTICES.md** - Comprehensive resume improvement guide from Tech
  Interview Handbook
=======
- **BEST_PRACTICES.md** - Comprehensive resume improvement guide from Tech Interview Handbook
>>>>>>> 78bd9bb (add resume creator tool)
- **EXAMPLES.md** - Before/after examples and common patterns

## Success Metrics

A successful resume from this skill:
<<<<<<< HEAD

=======
>>>>>>> 78bd9bb (add resume creator tool)
- Passes ATS screening (text highlightable, single-column, keyword-rich)
- Grabs recruiter attention in 6 seconds (clear value proposition)
- Shows quantifiable impact (80%+ bullets with metrics)
- Fits on one page (for early career)
- Compiles cleanly to professional PDF
- Both .tex and .pdf delivered to user

## Additional Resources

- Tech Interview Handbook: https://www.techinterviewhandbook.org/resume/
- Resume Review Portal: https://app.techinterviewhandbook.org/resumes
- ATS Testing: Resume Worded, Jobscan
- LaTeX Documentation: Overleaf guides

---

<<<<<<< HEAD
Remember: A resume is a strategic marketing document. Every word should
demonstrate value, every bullet should show impact, and every metric should
prove results. Quality over quantity - one page of powerful achievements beats
two pages of responsibilities.
=======
Remember: A resume is a strategic marketing document. Every word should demonstrate value, every bullet should show impact, and every metric should prove results. Quality over quantity - one page of powerful achievements beats two pages of responsibilities.
>>>>>>> 78bd9bb (add resume creator tool)
