https://tombetthauser.github.io/likebook/thumb1.png

# Welcome to the Likebook Wiki!

Below are some ideas for the possible design, schema and build plan for Likebook.

<br>

## Basic Idea

Likebook would be a pared down facebook / social media clone designed to operate only with the like feature. Would it even work as a usable platform with only user auth and the ability to like things? Unclear, but ultimately it would just be an entertaining portfolio piece.

<br>

## Stack Choice

It would probably be quickest to use a MERN stack running off a free Atlas cluster. AWS would only be necessary if profile photos were needed, websockets could be incorporated as a bonus for instant updates and GraphQL could be integrated for practice.

Alternately it could be built with Rails and Postgres, this might take longer but could be good practice.

<br>

## Basic Schema

### users table

<br>

|column_name | datatype etc. |
|:------   |:-----|
| id       | primary key / integer / not null |
| username       | string / unique / not null |
| password_digest       | string |
| session_token       | string |
| timestamp | integer / not null |

<br>

### likes table

|column_name | datatype etc. |
|:------   |:-----|
| id       | primary key / integer / not null |
| like_target | foreign key / integer / not null |
| author_id | foreign key / integer / not null |
| timestamp | integer / not null |



