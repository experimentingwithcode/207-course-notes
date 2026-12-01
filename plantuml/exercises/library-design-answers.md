# Chapter 8 exercises: draft answers

These are drafts, one defensible set of answers. The exercise is open-ended, so
compare them with your own work and with a classmate's, and keep whichever
choices you can defend better. The diagram is in
[library-uml-starter.puml](library-uml-starter.puml).

## Question 1: design choices

- **Reject** "library" as a class: it is the system under design, not a thing the
  system holds. "Loan period" and "title" are values, so they become fields.
- **Books and DVDs** differ only in loan period, so they are one class,
  `LoanableItem`, with a `loanPeriodDays` field. Subclasses would be empty boxes.
  Add `Book` and `DVD` subclasses only once they behave differently.
- **Reference-only items** get their own subclass, `ReferenceItem`, with no
  borrowing operations. Because "cannot be borrowed" is a fixed property of the
  item type, an interface such as `Borrowable` would only pay off if the same
  type could be loanable on some objects and not others.
- **Member and Librarian** share no behaviour in the specification, and the
  specification says nothing about what they have in common. Leave out a
  `Person` supertype until something shared appears, such as librarians also
  logging in.
- **Hold** is its own class, linking a member to a `LoanableItem`. It does not
  belong to the member or the item alone.

## Question 2: scenario walk-through

**Scenario:** a member places a hold on an item that is currently on loan.

1. `Member.placeHold(item)`. The member is responsible, and needs to know
   whether the item is on loan. **Missing:** no class answers that yet. Add
   `LoanableItem.isOnLoan()`.
2. The member asks the item `isOnLoan()`. If it is `false`, the hold is refused.
   The specification allows holds only on items on loan, so this rule is now part
   of `placeHold`.
3. A `Hold` is created for this member and item. **Missing:** the hold must be
   stored somewhere that can be found later. Add a queue of holds to
   `LoanableItem`, plus `addHold(hold)`.
4. The member gets a hold confirmation back.

Running the scenario again "in your head" shows that the hold has to be acted on
when the item comes back, which is a second scenario. It adds
`LoanableItem.returnItem()`, which notifies the first hold in the queue.

**Which class should know whether an item is on loan?**

- **`LoanableItem` (chosen).** Every borrow and hold is about a specific item, so the
  check is local and the item already holds its waiting holds. Trade-off: the item
  takes on loan-state responsibilities.
- **`Loan`.** A loan object exists exactly while the loan lasts, so "is there a
  loan for this item?" is a natural question. Trade-off: answering it means finding
  the loan among all loans, which needs an extra lookup structure.
- **A central `Library` or catalogue.** It can answer any question quickly.
  Trade-off: it tends to grow into a class that does everything.

For a specification this small, `LoanableItem` is the simplest choice.

## Question 3: use case

**Name:** Reserve a study room

**Primary actor:** Student

**Preconditions:**

* The student is signed in.
* The student has selected a room, a date, and a time.

**Trigger:** The student asks to reserve the selected room for the selected date and time.

**Success outcome:** The room is reserved for the student at that time, and the
student has seen a confirmation.

**Main success scenario:**

1. The student asks to reserve the selected room at the selected date and time.
2. The system checks that the room is still available at that time.
3. The system records the reservation for the student.
4. The system displays a confirmation of the reservation.

**Extensions:**

* **2a.** The room has become unavailable since the student selected it.
  1. The system explains that the room is no longer available.
  2. The system records no reservation, and the use case ends.
* **3a.** The system cannot record the reservation.
  1. The system explains that the reservation was not made and that the student may try again.
  2. The system records no reservation, and the use case ends.

Extension 3a is the other plausible failure. The student sees an error, and nothing
changes in the system.

**Review:** This use case pursues one goal. The preconditions are facts that are
already true, not steps. The alternative paths are kept apart from the success
path. The success outcome can be tested by checking for a recorded reservation. The
steps do not name UI widgets, classes, or database operations.
