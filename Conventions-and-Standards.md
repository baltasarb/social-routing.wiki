# Conventions

## Table of Contents
* [Markdown](#markdown)
* [PostgreSQL](#postgresql)

## Markdown

### File naming

Wiki files should be named:
`File-Name.md`.

## PostgreSQL

* Keywords all in uppercase.
    * Correct: `SELECT`, `DROP`;
    * Incorrect: `select`, `Drop`;
* Table and variable names in PascalCase, a [camelCase](https://en.wikipedia.org/wiki/Camel_case#Programming_and_coding) variant, where each each word starts with an uppercase Letter: 
    * Correct: `UserId`, `UserRoutes`.
    * Incorrect: `userId`, `user-routes`, `Userid`, `user_id`.
* Each query should end with a semi-colon.
* The primary key should refer the table it belong to:

    * Correct:
    ```SQL
    SELECT UserId FROM user;
    ```
     * Incorrect:
    ```SQL
    SELECT id FROM user;
    ```
* Foreign keys and fields should be named consistently across all tables. For instance if a field is called `zip` there should not be one called `zipCode` in another table.
* Column and Table names should be singular, `User` instead of `Ùsers`.
* Prefixing and Suffixing should be avoided.