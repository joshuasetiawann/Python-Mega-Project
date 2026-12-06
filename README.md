<div align="center">

# 🐍 Python Mega Project

**A collection of small Python programs for practicing one idea at a time.**

![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat&logo=python&logoColor=white)
![Interface CLI](https://img.shields.io/badge/Interface-CLI-4B5563?style=flat)

</div>

---

Explore algorithms, number problems, text processing, and simple network utilities through standalone command-line scripts. There is no single application launcher: pick a program, read it, and run it from the terminal.

## Explore the collection

| Folder | Examples |
| --- | --- |
| [classic-algorithms/](classic-algorithms/) | Collatz sequence, Sieve of Eratosthenes, sorting |
| [numbers/](numbers/) | Fibonacci, factorials, prime factors, binary conversion, calculators |
| [text/](text/) | Palindromes, vowel counts, word counts, regular expressions, FizzBuzz |
| [networking/](networking/) | Website availability, country lookup, WHOIS, port-scanner exercise |
| [security/](security/) | Caesar-cipher exercise |
| [web/](web/) | Page scraping, time, and weather experiments |

## Start with a small exercise

Install Python 3, clone the repository, and run one script:

```bash
git clone https://github.com/joshuasetiawann/Python-Mega-Project.git
cd Python-Mega-Project
python text/checkPalindrome.py
```

Other starting points:

```bash
python text/countVowels.py
python classic-algorithms/sieveOfEratosthenes.py
python numbers/bin2Dec.py
```

Follow the terminal prompts. Read a script before running it to understand its input and output.

## Dependencies and compatibility

Many exercises use only Python's standard library. Some networking and web scripts import `requests`, `beautifulsoup4`, or `geopy`; install only the dependencies needed by the script you choose, ideally in a virtual environment.

These are learning examples with mixed ages and completeness. External websites and APIs can change, and older dependency APIs may need updating. There is no repository-wide dependency lockfile or automated test suite. Use network-scanning exercises only with systems you own or have permission to test.

## Suggested learning workflow

1. Predict the output for a small input.
2. Run the script and compare the result.
3. Trace each variable and loop.
4. Try an edge case, then improve validation or add a small feature.

Keep improvements focused on one exercise so the behavior stays easy to understand.
