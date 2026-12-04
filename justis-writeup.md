# Justis's Writeup

## 1\. What changed from the spec, and why?

* Originally we didn't allow duplicate names but now we do. We switched to unique fan IDs, because two different fans can have the same name.
* Position is not stored  but calculated. Nothing has to stay in sync when a fan leaves.
* Leaving a fan who isn't there returns `false`, and `getPosition` returns -1. This follows our "don't crash" rule.
* Fan Club Priority uses two deques. We planned to use `addFront()`, but that would put the newest member ahead of older members and break first-in, first-out (FIFO). Two lines keep FIFO inside each group.

## 2\. What does "separation of concerns" mean to me now?

In Week 10, I thought it meant putting the GUI in its own file. Now I think it means each class has one job and knows as little as possible about the others. `LinkedDeque` only stores things in order. `WaitlistModel` knows the rules. `WaitlistView` only shows things. The controller only passes actions to the model and catches the errors.

## 3\. Where did keeping the model and view apart pay off?

We could test the model without ever opening a window. `LinkedDequeTest` and `WaitlistModelTest` never create the view or controller. It also helped when we added fan club priority. The view only had to read `isFanClubMember()` on a `Fan`, and it never touched the model.

## 4\. What did the D4 feature reveal, and what would I draw differently?

Fan Club Priority changed four classes, which matched our D3 prediction. `LinkedDeque` did not change at all. The feature showed me that our errors and "Now serving" messages are `JOptionPane` dialogs in the controller. They block the screen, and they would get in the way of notifications and Demo Mode. If I started over, I would draw a message area in `WaitlistView` (`displayMessage`) and send every message through it. I would also add a way to change a waiting fan's membership, since right now a fan can't move between lines.

## 5\. Where did MVC feel like overhead, and how did I handle it?

It felt like overhead when one checkbox had to go from the view, to the controller, to the model. Adding it meant a new parameter in `handleJoin`. It was handled by keeping the controller thin and adding an overload `handleJoin(name, fanClubMember)` and keeping `handleJoin(name)`. That way old code and tests still worked.

## 6\. How did my use of GenAI change across the three projects?

* For project 1, I only used GenAI to brainstorm classes and methods. The design and decisions were ours.
* For project 2, I used it to make lots of tests for each method. I still had to read them and check that they matched what the code should do.
* For project 3, I used it to generate code for the more complex methods and ensure our classes communicated correctly. I checked the code by running the tests and reading it line by line.

As my GenAI use grew, checking the output became more important, because code that looks right can still break the front and back references in the deque.

