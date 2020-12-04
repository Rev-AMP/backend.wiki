![ERD](https://github.com/Epic-ERP/media/raw/main/2020-12-04_ERD_concise.png)

# Models

## School

- id (pk)
- Name
- Head

## User

- id (pk)
- Email (unique)
- Full name
- Type
- base64 encoded profile picture
- Hashed password
- School (foreign key)

##  