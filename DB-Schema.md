![image](https://user-images.githubusercontent.com/91802108/157967510-698909b2-b934-4a9e-8fe0-731354562db5.png)
![image](https://user-images.githubusercontent.com/91802108/157967466-6d869ce7-6169-4c96-aefe-f452969828d1.png)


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

Table meme {
  id int [pk, increment]
  name varchar
  creator_id int
 }

Table comments {
  id int [pk, increment]
  users_id int
  content text
  meme_id int
}

Table likes {
  users_id int
  meme_id int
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




Ref: "likes"."users_id" > "users"."id"

Ref: "likes"."meme_id" < "meme"."id"

Ref: "users"."id" < "comments"."users_id"

Ref: "comments"."meme_id" < "meme"."id"

Ref: "meme"."creator_id" < "users"."id"