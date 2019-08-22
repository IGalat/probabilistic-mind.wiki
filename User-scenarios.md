# Scenario: answer the questions

Goal: provide the Player with the questions from the chosen set to determine his calibration. The calibration level with the correct answers should be continuously shown to the Player because the feedback loop is the main way of learning

Environment: Given the set of questions, some previous historical data, score = 0.

Interactions:

The Player starts the session <-> The first question is given back to him.
The Player answer the question <-> Correct answer and points are shown to him.
The Player answer the N question <-> Correct answer and points are shown to him. Also Analytics with current calibration 

# Scenario: answer the single question

Goal: of the Player is to distribute the probabilities, see if he made it right and how the score is changed.

Environment: the score from the previous answer. The question and answers layout.

Interactions:
//TO DO