# 📚 MockTest Hub - Exam Questions Repository

A comprehensive collection of competitive exam questions in structured JSON format, designed for the [MockTest Hub](https://github.c### Setting Up Development Environment

```bash
# Clone the repository
git clone https://github.com/AdithSuresh2004/exam_questions.git
cd exam_questions

# Install dependencies (for validation scripts)
# npm install

# Validate all questions
# npm run validate

# Run tests
# npm test
```

> **Note**: Development tools and validation scripts are currently under development and not yet available.04/mocktest-hub) platform. This repository contains high-quality questions for various entrance exams with detailed explanations and LaTeX math support.

[![Questions]### Development Tools

<!-- Currently under development -->
<!-- 
### Validation Scripts
- `validate.js` - JSON schema validation
- `latex-check.js` - LaTeX syntax verification
- `duplicate-check.js` - Question ID uniqueness
- `quality-check.js` - Content quality assessment

### Utility Scripts
- `merge.js` - Combine question sets
- `export.js` - Generate different formats
- `stats.js` - Generate statistics reports
- `backup.js` - Create repository backups
-->

> **Note**: Development tools and utility scripts are currently under development and will be available in future releases.shields.io/badge/Questions-1000+-brightgreen.svg)](https://github.com/AdithSuresh2004/exam_questions)
[![JSON Schema](https://img.shields.io/badge/Format-JSON_Schema-blue.svg)](https://json-schema.org/)
[![LaTeX Support](https://img.shields.io/badge/Math-LaTeX_Supported-orange.svg)](https://katex.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📋 Overview

This repository serves as the question bank for MockTest Hub, containing professionally curated questions for competitive entrance examinations. All questions are structured in JSON format with comprehensive metadata, detailed explanations, and full LaTeX math rendering support.

### 🎯 Supported Exams

- **NIMCET** - National Institute of Technology MCA Common Entrance Test
- **CUET PG** - Central Universities Entrance Test (Postgraduate)
- **GATE** - Graduate Aptitude Test in Engineering
- **JAM** - Joint Admission Test for M.Sc.
- **Custom Exams** - Community-contributed question sets

## 🏗️ Repository Structure

```
exam_questions/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── nimcet/
│   ├── mathematics/
│   │   ├── calculus/
│   │   ├── algebra/
│   │   ├── geometry/
│   │   └── statistics/
│   ├── computer-science/
│   │   ├── programming/
│   │   ├── data-structures/
│   │   ├── algorithms/
│   │   └── database/
│   ├── logical-reasoning/
│   └── english/
├── cuet-pg/
│   ├── computer-science/
│   ├── mathematics/
│   └── reasoning/
├── gate/
│   ├── computer-science/
│   ├── electronics/
│   └── mechanical/
└── utils/
    ├── validate.js
    ├── merge.js
    └── export.js
```

## 📄 JSON Schema & Format

### Exam File Structure

```json
{
  "exam_id": "nimcet_2025_mock_1",
  "exam_name": "NIMCET 2025 Mock Test 1",
  "exam_conducting_body": "NIU (Noida International University)",
  "duration_minutes": 120,
  "total_marks": 1000,
  "total_questions": 120,
  "marking_scheme": {
    "mathematics": {
      "correct_answer": 12,
      "incorrect_answer": -3,
      "unattempted": 0
    },
    "analytical_ability": {
      "correct_answer": 6,
      "incorrect_answer": -1.5,
      "unattempted": 0
    }
  },
  "medium": ["Hindi", "English"],
  "instructions": "Read all instructions carefully before starting the exam.",
  "sections": [
    {
      "section_id": "A",
      "section_name": "Mathematics",
      "max_marks": 600,
      "question_count": 50,
      "instructions": "50 questions, each +12 for correct, -3 for wrong.",
      "questions": [...]
    }
  ]
}
```

### Question Structure

```json
{
  "q_id": "A1",
  "question_text": "Evaluate the definite integral:\n$$\\int_0^{\\pi/2} \\sin^3 x \\cos^2 x \\, dx$$",
  "options": [
    {"opt_id": "1", "text": "$\\frac{2}{15}$"},
    {"opt_id": "2", "text": "$\\frac{4}{15}$"},
    {"opt_id": "3", "text": "$\\frac{8}{15}$"},
    {"opt_id": "4", "text": "$\\frac{16}{15}$"}
  ],
  "correct_opt_id": "1",
  "marks": 12,
  "negative_marks": -3,
  "difficulty": "hard",
  "topic": "Integration",
  "subject": "Mathematics",
  "explanation": "Using substitution $u = \\cos x$, $du = -\\sin x \\, dx$:\n$$\\int \\sin^3 x \\cos^2 x \\, dx = \\int (1-u^2)u^2(-du)$$\nEvaluating from 0 to $\\pi/2$ gives $\\frac{2}{15}$",
  "solution_steps": [
    "Apply substitution method",
    "Simplify the integrand",
    "Evaluate definite integral",
    "Calculate final result"
  ],
  "keywords": ["integration", "trigonometry", "substitution"],
  "created_by": "AdithSuresh2004",
  "reviewed": true,
  "last_updated": "2025-01-07"
}
```

## 🧮 LaTeX Math Support

This repository fully supports LaTeX mathematical expressions using KaTeX rendering:

### Inline Math
Use single dollar signs for inline expressions:
```json
"question_text": "Find the value of $x$ when $x^2 = 16$"
```

### Block Math
Use double dollar signs for display equations:
```json
"question_text": "Solve the equation:\n$$\\int_{0}^{1} x^2 dx = \\frac{x^3}{3}\\Big|_0^1$$"
```

### Common Symbols

| Symbol | LaTeX Code | Usage |
|--------|------------|-------|
| α, β, γ | `\alpha`, `\beta`, `\gamma` | Greek letters |
| ∞ | `\infty` | Infinity |
| ∑ | `\sum_{i=1}^{n}` | Summation |
| ∫ | `\int_{a}^{b}` | Integration |
| √ | `\sqrt{x}` | Square root |
| ≤, ≥ | `\leq`, `\geq` | Inequalities |
| ± | `\pm` | Plus-minus |

### Advanced Examples

**Matrices:**
```latex
$$\begin{bmatrix} a & b \\ c & d \end{bmatrix}$$
```

**Fractions:**
```latex
$$\frac{numerator}{denominator}$$
```

**Limits:**
```latex
$$\lim_{x \to 0} \frac{\sin x}{x} = 1$$
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ (for validation scripts)
- JSON knowledge
- LaTeX basics (for math expressions)
- Git for version control

### Setting Up Development Environment

```bash
# Clone the repository
git clone https://github.com/AdithSuresh2004/exam_questions.git
cd exam_questions

# Install dependencies (for validation tools)
npm install

# Validate all questions
npm run validate

# Run tests
npm test
```

### Adding New Questions

1. **Choose appropriate directory structure**
   ```
   exam_name/subject/topic/question_file.json
   ```

2. **Follow the JSON schema**
   - Use the provided schema files in `/schemas`
   - Validate your JSON before submitting

3. **Include comprehensive explanations**
   - Step-by-step solutions
   - Alternative methods where applicable
   - Visual aids using LaTeX when helpful

4. **Test mathematical expressions**
   - Verify LaTeX rendering using [KaTeX demo](https://katex.org/)
   - Ensure proper escaping in JSON strings

## 📊 Question Statistics

### Current Collection
- **Total Questions**: 1,000+
- **NIMCET Questions**: 500+
- **CUET PG Questions**: 300+
- **GATE Questions**: 200+

### By Difficulty
- **Easy**: 30%
- **Medium**: 50%
- **Hard**: 20%

### By Subject
- **Mathematics**: 40%
- **Computer Science**: 30%
- **Logical Reasoning**: 20%
- **English**: 10%

## ✅ Quality Standards

### Question Requirements
- ✅ **Accurate Content**: All questions must be factually correct
- ✅ **Clear Language**: Unambiguous and professional language
- ✅ **Detailed Explanations**: Step-by-step solutions with reasoning
- ✅ **Proper Formatting**: Consistent JSON structure and LaTeX syntax
- ✅ **Appropriate Difficulty**: Correctly tagged difficulty levels
- ✅ **Original Content**: No copyright violations

### Review Process
1. **Automated Validation**: JSON schema and LaTeX syntax checking
2. **Peer Review**: Community review for accuracy and clarity
3. **Expert Review**: Subject matter expert verification
4. **Final Approval**: Maintainer approval before merge

## 🤝 Contributing

We welcome contributions from educators, students, and subject matter experts!

### Types of Contributions
- 📝 **New Questions**: Add original questions with explanations
- 🔧 **Bug Fixes**: Correct errors in existing questions
- 📚 **Documentation**: Improve guides and examples
- 🧪 **Testing**: Help validate and review questions
- 🎨 **Enhancements**: Improve question formats and structures

### Contribution Process

1. **Fork the Repository**
   ```bash
   git fork https://github.com/AdithSuresh2004/exam_questions.git
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b add-calculus-questions
   ```

3. **Add Your Questions**
   - Follow the established directory structure
   - Use the JSON schema template
   - Include comprehensive explanations
   - Test LaTeX expressions

4. **Validate Your Changes**
   ```bash
   # npm run validate
   # npm run lint
   ```
   
   > **Note**: Automated validation tools are currently under development.

5. **Submit Pull Request**
   - Provide clear description of changes
   - Include sample questions in PR description
   - Reference any related issues

### Guidelines for Contributors

#### Question Creation Best Practices
- **Research thoroughly** before creating questions
- **Provide multiple solution approaches** where applicable
- **Include real-world applications** when relevant
- **Use consistent terminology** throughout explanations
- **Cite sources** for complex theoretical concepts

#### LaTeX Guidelines
- **Test rendering** using KaTeX demo before submission
- **Use proper spacing** in mathematical expressions
- **Escape backslashes** correctly in JSON strings
- **Keep expressions readable** and well-formatted
- **Include alternative text** for accessibility

#### JSON Formatting
- **Use consistent indentation** (2 spaces)
- **Validate JSON syntax** before submission
- **Follow naming conventions** for IDs and fields
- **Include all required fields** as per schema
- **Use descriptive commit messages**

## 🔍 Validation & Testing

### Automated Validation
```bash
# Validate JSON schema
# npm run validate:schema

# Check LaTeX syntax
# npm run validate:latex

# Run all validation tests
# npm run validate:all

# Generate validation report
# npm run report
```

> **Note**: Automated validation tools are currently under development.

### Manual Testing Checklist
- [ ] Question text is clear and unambiguous
- [ ] All four options are plausible
- [ ] Correct answer is definitively correct
- [ ] Explanation is comprehensive and accurate
- [ ] LaTeX renders correctly
- [ ] Difficulty level is appropriate
- [ ] JSON structure follows schema

## 📈 Integration with MockTest Hub

This repository is designed to work seamlessly with MockTest Hub:

### Data Flow
1. **Questions authored** in this repository
2. **Validation and review** process completed
3. **Automatic synchronization** with MockTest Hub
4. **Dynamic loading** in the exam platform
5. **Real-time rendering** with LaTeX support

### File Organization
```
MockTest Hub reads from:
├── data/
│   ├── nimcet/
│   │   └── nimcet_mock1.json
│   ├── cuet-pg/
│   │   └── cuet_pg_mock1.json
│   └── manifest.json
```

## 🛠️ Development Tools

### Validation Scripts
- `validate.js` - JSON schema validation
- `latex-check.js` - LaTeX syntax verification
- `duplicate-check.js` - Question ID uniqueness
- `quality-check.js` - Content quality assessment

### Utility Scripts
- `merge.js` - Combine question sets
- `export.js` - Generate different formats
- `stats.js` - Generate statistics reports
- `backup.js` - Create repository backups

### Testing Framework
```bash
# Run unit tests
# npm test

# Run integration tests
# npm run test:integration

# Generate coverage report
# npm run test:coverage
```

> **Note**: Testing framework is currently under development.

## 📞 Support & Community

### Getting Help
- **📖 Documentation**: Check the detailed guides in `/docs`
- **❓ Issues**: Report problems or ask questions
- **💬 Discussions**: Join community discussions on GitHub
- **📧 Contact**: Reach out to maintainers directly

### Community Guidelines
- **Be respectful** and professional in all interactions
- **Follow academic integrity** principles
- **Provide constructive feedback** during reviews
- **Help newcomers** understand the contribution process
- **Maintain high quality standards** in all contributions

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### Educational Use
- ✅ **Free for educational purposes**
- ✅ **Open source and transparent**
- ✅ **Attribution required**
- ✅ **Commercial use allowed with attribution**

### Content Rights
- All questions are original or used under fair use
- Contributors retain attribution rights
- Educational use encouraged and promoted
- Commercial use requires proper attribution

## 👥 Contributors

### Core Team
- **Adith Suresh** - [@AdithSuresh2004](https://github.com/AdithSuresh2004) - Project Lead & Maintainer

### Contributors by Category

#### Subject Matter Experts
- Mathematics specialists
- Computer Science professionals
- Education professionals
- Industry experts

#### Community Contributors
- Students preparing for exams
- Educators and teachers
- Open source enthusiasts
- Quality assurance volunteers

## 🙏 Acknowledgments

### Special Thanks
- **Educational institutions** providing syllabus guidelines
- **Students and educators** for valuable feedback and testing
- **Open source community** for tools and libraries
- **Subject matter experts** for content validation and review

### Inspiration & Resources
- Official exam conducting bodies (NTA, NIU, etc.)
- Educational research on effective assessment
- Open educational resources (OER) community
- Academic publishers and educational content creators

##  Repository Statistics

[![GitHub stars](https://img.shields.io/github/stars/AdithSuresh2004/exam_questions?style=social)](https://github.com/AdithSuresh2004/exam_questions/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/AdithSuresh2004/exam_questions?style=social)](https://github.com/AdithSuresh2004/exam_questions/network/members)
[![GitHub issues](https://img.shields.io/github/issues/AdithSuresh2004/exam_questions)](https://github.com/AdithSuresh2004/exam_questions/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/AdithSuresh2004/exam_questions)](https://github.com/AdithSuresh2004/exam_questions/pulls)

---

<div align="center">

**🌟 Star this repository if you find it helpful! 🌟**

**Help us build the largest open-source question bank for competitive exams! 📚✨**

*Democratizing education through open knowledge sharing*

**Related Projects:**
- 🎯 [MockTest Hub](https://github.com/AdithSuresh2004/mocktest-hub) - The main exam platform

</div>