![image](https://user-images.githubusercontent.com/91802108/159185765-8e1acf6e-6fe3-4c75-93c0-15ec3fb65f67.png)
![image](https://user-images.githubusercontent.com/91802108/159185772-b0e2b498-8ea1-4c75-9b38-1d36c4075717.png)



https://dbdiagram.io/d/623794a9bed6183873c80cfa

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
  meme_url varchar
  user_id int
 }

Table comments {
  id int [pk, increment]
  user_id int
  content text
  meme_id int
}

Table likes {
  user_id int
  memes_id int
  liked boolean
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




Ref: "likes"."user_id" > "users"."id"

Ref: "likes"."memes_id" < "memes"."id"

Ref: "users"."id" < "comments"."user_id"

Ref: "comments"."meme_id" < "memes"."id"

Ref: "memes"."user_id" < "users"."id"