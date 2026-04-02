# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:**

A **database** is an organized system for storing, managing, and getting structured data persistently. Unlike a JavaScript array, data in a database survives server restarts because it is saved to a disk instead of being in memory. Databases also handle large amounts of data much more efficiently, and allow multiple users or services to query the same data at once. They also provide built-in tools for filtering, sorting, and relating data that would require a lot of manual code to replicate in JavaScript.

---

## Question 2

What is a primary key? Why does every table need one?

**Your answer:**

A **primary key** is a column that uniquely identifies each row in a table. No two rows can share the same primary key value, and it can never be `null`. Every table needs one so that you can reliably target a specific record when querying, updating, or deleting. Without a primary key, there would be no guaranteed way to distinguish one row from another, especially if other columns share the same values.

---

## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: *"It returns the 5 most recently published fiction books."*

**Your answer:**


It returns all columns for the 5 most recently published fiction books, sorted from newest to oldest.

---

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:**

Running `DELETE FROM books` without a `WHERE` clause permanently deletes every single row in the table. There is no confirmation prompt or undo and the data is simply gone. This is dangerous because one mistyped or incomplete command can wipe out an entire dataset instantly.

---

## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:**

`ORDER BY` controls the sort order of the results, while `LIMIT` controls how many rows are returned. You can use either one without the other. For example, `SELECT * FROM books ORDER BY rating DESC` returns all books sorted by rating with no cap on results, and `SELECT * FROM books LIMIT 3` returns the first 3 rows in whatever default order the database chooses. That said, using `LIMIT` without `ORDER BY` is unpredictable, since without sorting the database has no guaranteed order to pick rows from.
