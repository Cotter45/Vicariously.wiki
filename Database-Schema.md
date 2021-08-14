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

## UserInterests
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| interest | varcharacter | not null, unique |
| userId | integer | not null, references Users.id |

## Posts 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| address | varcharacter | not null |
| city | varcharacter | not null |
| state | varcharacter | not null |
| country | dateonly | not null |
| lat | decimal | |
| lng | decimal | | 
| description | text | not null |
| hostId | integer | not null, references Users.id |

## PostRules 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| rule | text | not null |
| postId | integer | not null, references Posts.id |

## Categories 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| category | varcharacter | not null, unique |

## PostCategories 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| postId | integer | not null, references Posts.id |
| categoryId | integer | not null, references Categories.id |

## Images 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| imageUrl | text | not null |
| postId | integer | not null, references Posts.id |

## Bookings 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| startDate | varcharacter | not null |
| endDate | varcharacter | not null |
| confirmed | boolean | not null |
| postId | integer | not null, references Posts.id |
| guestId | integer | not null, references Users.id |

## UserReviews 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| rating | integer | not null |
| review | text | not null |
| reviewerId | integer | not null, references Users.id |
| userId | integer | not null, references Users.id |

## PostReviews 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| rating | integer | not null |
| review | text | not null |
| reviewerId | integer | not null, references Users.id |
| userId | integer | not null, references Users.id |

## UserMessages 
| column name | data type | details |
|------------|----------|--------|
| id | serial | not null |
| message | text | not null |
| read | boolean | not null |
| userOneId | integer | not null, references Users.id |
| userTwoId | integer | not null, references Users.id |





