# AI Usage Log

## Entry 1 — Week 1 Lab
* **Tool:** GitHub Copilot Chat
* **What I asked:** "Write a Python function average(grades) that returns the average of a list of numbers."
* **What it gave me:** It generated a basic function returning `sum(grades) / len(grades)`.
* **What was wrong or missing:** It did not handle an empty list (`[]`), which caused a `ZeroDivisionError` instead of returning `0` as required by the lab rules.
* **How I checked it:** I created `test_grades.py` with unit tests for a normal list, a single grade, an empty list, and float grades, then ran `python -m pytest`.
* **What I changed:** I added an `if not grades: return 0` guard clause at the start of the `average` function so all `pytest` cases pass.