![Screen Shot 2022-03-07 at 16 17 18](https://user-images.githubusercontent.com/18482572/157140443-6c2c3856-5efb-4f78-b804-107d242b8317.png)
![Screen Shot 2022-03-07 at 16 19 00](https://user-images.githubusercontent.com/18482572/157140530-ca6e554e-2e27-4a52-bb86-281554fc3560.png)


https://dbdiagram.io/d/6226932d61d06e6eadbc5e94

//// -- Tables and References

// Creating tables
Table users {
  id int [pk, increment] // auto-increment
  first_name varchar
  last_name varchar
  email varchar
  password varchar
}

Table memes {
  id int [pk, increment]
  name varchar
  creator_id int
 }

Table comments {
  id int [pk, increment]
  users_id int
  content text
  memes_id int
}

Table likes {
  users_id int
  memes_id int
}

// Users to Comments = one to many
// Comments to Users = many to one

// Memes to Likes = one to many
// Likes to Memes = many to one

// Comments to Memes = many to one
// Memes to Coments = one to many

// Users to Memes = one to many
// Memes to Users = many to one

// Users to Likes = one to many
// Likes to Users = many to one