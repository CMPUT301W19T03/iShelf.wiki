## User stories:
US 01.01.01 (1)

As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).

- the owner wants to be able to lend new books

US 01.02.01 (8)

As an owner, I want the book description by scanning it off the book (at least the ISBN).

- the owner wants to be able to easily add his new books

US 01.03.01 (1)

As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed.

- the user wants to see if books are available and its current status

US 01.04.01 (2)

As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.

- the owner wants to see their book library

US 01.05.01 (4)

As an owner, I want to view a list of all my books, filtered by status.

- the owner wants to have a filter view of his books

US 01.06.01 (2)

As an owner, I want to view and edit a book description in my books.

- if he enters it in by mistake or the book description is updated by the author

US 01.07.01 (1)

As an owner, I want to delete a book in my books.

- the owner loses a book or stops wanting to lend it out

## User profile
US 02.01.01 (4)

As an owner or borrower, I want a profile with a unique username and my contact information.

- useful in setting up a meeting

US 02.02.01 (2)

As an owner or borrower, I want to edit the contact information in my profile.

- if information changes



US 02.03.01 (2)

As an owner or borrower, I want to retrieve and show the profile of a presented username.

- need to check if user/borrower is credible/in close location

## Searching

US 03.01.01 (8)

As a borrower, I want to specify a set of keywords, and search for all books that are not currently 
accepted or borrowed whose description contains all the keywords.

- needs to be able to search by genre or keyword according to user tastes

US 03.02.01 (4)

As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status.

- screen should show a list of all currently available books to browse from

## Requesting

US 04.01.01 (2)

As a borrower, I want to request a book that is not currently accepted or borrowed.

- the borrower want to be able to request a book in the case that it becomes available

US 04.02.01 (2)

As a borrower, I want to view a list of books I have requested, each book with its description, and 
owner username.

- the borrower wants to see which books they have requested, and the associated information

US 04.03.01 (4)

As an owner, I want to be notified of a request.

- notify so owner can reply in a timely manner

US 04.04.01 (2)

As an owner, I want to view all the requests on one of my books.

- owner needs to know who wants their book and how many requests there are

## Accepting

US 05.01.01 (1)

As an owner, I want to accept a request on one of my books. (Any other requests are declined.)

- the owner wants to be able to lend their book out to a borrower of their choice, and let the borrower know that they have chosen them


US 05.02.01 (1)

As an owner, I want to decline a request on one of my books.

- the owner want to be able to decline a request to borrow their books

US 05.03.01 (4)

As a borrower, I want to be notified of an accepted request.

- the borrower wants to know when his request of borrowing got accepted 

US 05.04.01 (2)

As a borrower, I want to view a list of books I have requested that are accepted, each book with its 
description, and owner username.

- the borrower wants to see the list of books that have been accepted for his request to borrow

## Borrowing

US 06.01.01 (4)

As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.

- the owner want to easily register that he gave the book to the borrower

US 06.02.01 (4)

As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.

- the borrower want to easily register that he got the book from the lender

US 06.03.01 (2)

As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. 

- the borrower want to see the book he borrowed and from who he borrowed it

## Returning

US 07.01.01 (4)

As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.

- the borrower wants to be able to easily verify that they have returned the book

US 07.02.01 (4)

As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.

- the owner wants to be able to easily verify that the book has been returned to them


## Photographs

US 08.01.01 (2)

As an owner, I want to optionally attach a photograph to a book of mine.

- the owner wants to communicate the condition and existence of books they own to potential borrowers

US 08.02.01 (1)

As an owner, I want to delete any attached photograph for a book of mine.

- if the owner attaches the wrong photo, or no longer want potential borrowers to see their photo, they need to be able to remove the photo

US 08.03.01 (1)

As an owner or borrower, I want to view any attached photograph for a book.

- the borrower and owners wants to verify the condition and existence of books they want to borrow

## Location

US 09.01.01 (8)

As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.

- the owner needs to know where to go to give their book to the borrower

US 09.02.01 (8)

As a borrower, I want to view the geo location of where to receive a book I will be borrowing.

- the borrower needs to know where to go to receive the book from the owner


## WOW factor (32)

US 10.01.01 (1)

As a borrower, I want to be able to rate the condition of a book after returning it.

- The borrower wants to communicate the overall condition of a book they have lent

![](https://github.com/CMPUT301W19T03/iShelf/blob/master/doc/use_case1.png)

US 10.02.01 (1)

As a borrower, I want to be able to rate the owner after returning a book.

- the borrower wants to rate their overall interaction with a book owner

![](https://github.com/CMPUT301W19T03/iShelf/blob/master/doc/use_case2.png)

US 10.03.01 (1)

As a owner, I want to be able to rate a borrower after I have received a book I lent.

- the owner wants to rate their overall interaction with the borrower.

`
> +----------------------+----------------------------------------------------------------------------+
> | Use Case Name        | 10.03.01                                                                   |
> +======================+============================================================================+
> | Participating Actors | Book Owner                                                                 |
> +----------------------+----------------------------------------------------------------------------+
> | Goal                 | Rate the borrower of the book                                              |
> +----------------------+----------------------------------------------------------------------------+
> | Trigger              | The owner presses the accept button after the borrower returns the book    |
> +----------------------+----------------------------------------------------------------------------+
> | Precondition         | The borrower has borrower a book from the owner.                           |
> +----------------------+----------------------------------------------------------------------------+
> | Postcondition        | The owner's rating of the borrower has been added to the borrowers ratings |
> +----------------------+----------------------------------------------------------------------------+
> | Basic Flow           | 1. The borrower presses the return button                                  |
> |                      | 2. The owner presses the accept button                                     |
> |                      | 3. The owner is prompted to rate the overall experience with the borrower  |
> |                      | 4. The owner is also prompted to leave an optional comment                 |
> |                      | 5. The new rating is saved to the borrowers profile                        |
> +----------------------+----------------------------------------------------------------------------+
> | Exception            | 6. The owner does not want to rate the borrower, in which case no rating   |
> |                      | no rating is saved                                                         |
> +----------------------+----------------------------------------------------------------------------+
`


US 10.04.01 (1)

As a user, I want to be able to see an owners rating when viewing their profile.

- a user wants to know an owners rating when looking at their profile.

+----------------------+------------------------------------------------------------------------------+
| Use Case Name        | 10.04.01                                                                     |
+======================+==============================================================================+
| Participating Actors | User                                                                         |
+----------------------+------------------------------------------------------------------------------+
| Goal                 | View a book owner's rating on their profile                                  |
+----------------------+------------------------------------------------------------------------------+
| Trigger              | The User wants to view an owners rating                                      |
+----------------------+------------------------------------------------------------------------------+
| Precondition         | Both users must have the app and have created profiles. No other conditions  |
|                      | are necessary                                                                |
+----------------------+------------------------------------------------------------------------------+
| Postcondition        | The User has seen the book owner's rating on their profile                   |
+----------------------+------------------------------------------------------------------------------+
| Basic Flow           | 1. The User finds a book owner's profile                                     |
|                      | 1.1 Either by searching for the book owner by username                       |
|                      | 1.2 Or by selecting the book owner from a book                               |
|                      | 2. The User looks at the top of the user profile to see the book owner's     |
|                      | rating                                                                       |
+----------------------+------------------------------------------------------------------------------+
| Exception            | 6. The book owner has no owner ratings, in which case, 0 stars are displayed |
+----------------------+------------------------------------------------------------------------------+


US 10.05.01  (1)

As a borrower, I want to be able to see the condition rating of a book when viewing it.

- the borrower wants to be able to choose which books to borrow based on their condition.

US 10.06.01  (1)

As a user, I want to be able to see a borrowers rating when viewing their profile.

- a user wants to know a borrowers rating when looking at their profile.

US 10.07.01 (2)

As a borrower, I want to be able to filter potential books by their condition rating.

- a book in bad condition would be hard to read if it has pages missing, pen marks, etc.

US 10.08.01 (2)

As a borrower, I want to be able to filter potential books by their owner’s rating.

- don’t want to borrow from any creeps or people who don’t shower or other such conditions

US 10.09.01 (2)

As an owner, I want to be able to see borrower ratings when selecting a borrower to lend a book to.

- don’t want to lend to shady characters who steal books