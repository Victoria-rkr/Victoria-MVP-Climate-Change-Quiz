# Victoria’s MVP: Climate Change Quiz Game

## What problem does this MVP solve?

Climate Change is a serious problem affecting many countries, most notably small island developing states but many are unaware of how their personal interactions with the environment contribute to climate change.&nbsp;

This program gives users an interactive multiple-choice quiz to test their knowledge on climate change and impact. Plus it can run in both the terminal or in Google Colab, and it provides clear feedback and a final score.

---

## How the tool works

The program asks only 8 multiple-choice questions about climate change, in a random order each time you play:

- You get **3 attempts** for each question.  
- Only answers A, B, C, or D are accepted  
- Input is Case-Sensitive.

And at the end of the game, you get a scoreboard showing your results.

---

## Main Features

- Clean code using foundational python learnt during classes/modules  
- Multiple-choice questions stored in a list of dictionaries  
- Random question order for each play  
- 3 attempts per question with total attempts tracking  
- Input validation (only A/B/C/D allowed) and feedback after each input  
- Personal Score and Final scoreboard

## Python Concepts Used

- Lists and Dictionaries  
- `for` loops and `while` loops  
- `if` statements  
- Functions  
- `random.shuffle()` (to mix the questions)  
- `input()` and `print()`  
- Basic string methods (`.strip()` and `.upper()`)

&nbsp;This was made in Google Collab using built-in Python, no external libraries were used.

## How to Run the Project

### Option 1: Google Colab (Jupyter Notebook)

1. Go to [Google Colab](https://colab.research.google.com)  
2. Upload the file `Climate_Change_Quiz.ipynb`  
3. Run the cells from top to bottom or click “Run All”  
4. Scroll down past the Code, to the Quiz Section  
5. Type your answers (A, B, C, or D) when asked

### Option 2: Regular Python file

1. Download `climate_quiz_game.py`  
2. Open a terminal  
3. Run the command:

```sh
python climate_quiz_game.py
```

Both the Jupyter and Python code is available in the github.

## Example Output

```
==================================================
   Welcome to the Climate Change Quiz!
==================================================
You will get 3 attempts for each question.
Answer with A, B, C, or D only!

==================================================
Question 1
==================================================
Which gas contributes most to global warming?

  A) Oxygen
  B) Carbon dioxide
  C) Nitrogen
  D) Helium

Your answer (A/B/C/D) [3 tries left]: B
Correct! Well done.
```

And then at the end you will see a final scoreboard like this:

```
==================================================
           FINAL SCOREBOARD
==================================================
Total questions      : 8
Correct answers      : 6
Final score          : 6/8
Total attempts used  : 11
==================================================
```

So it tracks the total questions, how many answers you got correct, your final score and the total attempts you used for your entire play.

## Reflection

1. What problem does your MVP solve?

It gives people a simple and interactive way to test and improve their knowledge about climate change.

2. What was the most challenging part of building your project?

Making sure invalid input (like numbers or wrong letters) is handled properly without crashing the program and without counting as one of the 3 attempts. Also, coming up with the concept/structure in a quiz format was also a challenge.

3. What Python concepts or libraries did you use?

Lists, dictionaries, while loops, for loops, functions, if statements, and the built-in random module. No external libraries were used.

4. What is one feature you would add if you had more time?

I would add a leaderboard / scoreboard that saves the top scores so players can see how they compare with previous games. I would also like to add a display of what the user got wrong and further information on the topic. For example, if they answered the wrong greenhouse gas, at the end of the quiz a small note about greenhouse gasses.

---

## Files in this project

- `climate_quiz_game.py` → Main Python script  
- `Climate_Change_Quiz.ipynb` → Jupyter Notebook version (Google Colab)  
- `README.md` → This file