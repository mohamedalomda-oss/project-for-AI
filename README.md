# CF321 Project 2 - Smart Academic Advisor

Fundamentals of AI (CF321) - Knowledge Representation and Reasoning

## 1. Problem definition

Intended user: a student advisor.

The system answers one question: which students are ready to take the AI course?

The knowledge it needs is the courses each student has already completed. The
answer is never written in the ontology. It is derived by the reasoner from the
course each student completed.

## 2. Files

- project2AI.rdf  - the OWL ontology (open it in Protege 5.6.9)
- README.txt      - this file (rename it to README.md when you upload)

## 3. The ontology

Classes
- person
  - student
- course
  - AICourse
  - mathcourse

Object property
- completedcourse
  - Domain: student
  - Range: course

Individuals
- cs101  : mathcourse
- cs201  : AICourse
- sara   : student, completedcourse cs101
- omar   : student, completedcourse cs201
- nour   : student, completedcourse cs101

Defined class
- readyforai is equivalent to:  student and (completedcourse some mathcourse)

## 4. Reasoner

HermiT (the reasoner that ships with Protege 5.6.9).

Reasoner -> Start reasoner. After any change to the facts, use
Reasoner -> Synchronize reasoner so the results are up to date.

## 5. What the reasoner infers

Nobody asserts that sara or nour is readyforai. The reasoner infers it, because
each of them is a student who completed a course that belongs to mathcourse.

omar is not inferred to be readyforai, because cs201 belongs to AICourse, not
to mathcourse.

## 6. How to reproduce the result

1. Open project2AI.rdf in Protege 5.6.9.
2. Reasoner -> HermiT -> Start reasoner.
3. Open the DL Query tab.
4. Type readyforai in the query box and press Execute.
5. In the panel on the right, make sure Instances is ticked.
6. The Query results show: nour, sara.

## 7. Queries used

1. readyforai
   Answers: which students are ready for the AI course.
2. completedcourse some mathcourse
   Answers: the same question written as a restriction instead of a class name.
3. student
   Answers: all students in the model (omar, sara, nour).

## 8. Test cases

Case 1 - inferred conclusion
Input:      sara is a student and completedcourse cs101 (cs101 is a mathcourse).
Expected:   sara appears in the instances of readyforai.
Actual:     sara appears.

Case 2 - a fact that does not satisfy the rule
Input:      omar is a student and completedcourse cs201 (cs201 is an AICourse).
Expected:   omar does not appear in the instances of readyforai.
Actual:     omar does not appear.

Case 3 - a student with no course
Input:      nour is a student, with no completedcourse assertion.
Expected:   nour does not appear in the instances of readyforai.
Actual:     nour does not appear.

Case 4 - changing one input fact changes the inference
Input:      add completedcourse cs101 to nour, then synchronize the reasoner.
Expected:   nour now appears in the instances of readyforai.
Actual:     nour appears, next to sara.

Case 4 is the required case where changing an input fact changes what can be
inferred. The only change is one new assertion on one individual.

## 9. Note on the ontology IRI

The ontology IRI still reads untitled-ontology-3. This is only the internal
identifier Protege generated when the file was created. It does not affect the
model, the reasoner, or the results.
