[Lee esta página en español](README.md)

# Databricks practice quiz

A web page that asks you random questions to practice data analysis with Databricks.

**[Open the quiz](https://svn11x.github.io/test_dk_data_analyst/)**

![A question about Databricks with four options and buttons to get another, check it or see the solution.](docs/images/capture-question.en.svg)

## The idea in one minute

You are studying Databricks and reading notes does not show how much you remember.

With the quiz you test yourself:

1. **🎯 Filter.** Pick a category or keep them all.
2. **❓ Answer.** Mark one of the options.
3. **✅ Check.** See if you were right or ask for the solution.
4. **📚 Learn.** Read the explanation and open the sources.

## Words you will find

| Word | What it means |
| --- | --- |
| Databricks | A platform on the internet to work with large amounts of data. |
| JSON | A text file that keeps data in order. |
| Category | The topic of a question. |
| Source | A link where you can read more about the answer. |

## Quick start

To practice, just [open the page](https://svn11x.github.io/test_dk_data_analyst/). You install nothing.

For your own copy you need [Git](https://git-scm.com/downloads), which downloads the project, and [Python](https://www.python.org/downloads/), which here serves the page on your computer. Type this in a terminal, the window where you give orders with text:

```bash
git clone https://github.com/SVN11X/test_dk_data_analyst
cd test_dk_data_analyst
python -m http.server 8000
```

Then open `http://localhost:8000` in the browser. A question appears and, below it, how many were loaded. A double click on `index.html` is not enough, because the browser does not let it read the question file.

## One step further: what happens inside

![The page shows a random question, you pick an option and see the answer with its explanation.](docs/images/how-it-works.en.svg)

The page reads a JSON file with the questions, picks one at random and compares your option with the saved answer. There is no server of its own and your answers are not saved.

The questions and explanations are in English, and the buttons in Spanish. The category names mix languages. The repository does not say where the questions come from or who reviewed them. Confirm the answers in the official documentation.

## Go deeper

| If you want to | Read |
| --- | --- |
| See the original description, in Spanish | [Reference](docs/reference.md) |
| See or fix the questions | [Question file](assets/data/databricks_exam_QA_english_clean_explicit_sources.json) |
| Read the code | [index.html](index.html) |

## Contributing

You can open an issue, which is a report or a question on GitHub, to report a wrong answer.

## License

No license was chosen yet. Until then, the rights stay with the author.
