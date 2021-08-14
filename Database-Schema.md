# Table Layout

## Users 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| username | varcharacter | not null, unique |
| email | varcharacter | not null, unique |
| hashedPassword | varcharacter | not null |
| birthday | dateonly | not null |
| profilePicture | varcharacter | |
| description | text | not null | 
| online | boolean | not null |
