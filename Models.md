This is the model of our data:
Books
* Title (string)
* ISBN (int) (PK)
* Author (string) 
* Publisher (string)
* Pages (int)
* YearPublished (int)
Author
* Name (string) (PK)
* BirthDate (date) (PK)
* DeathDate (date)
* Country (string)
* Male (boolean)
Publisher
* Name (string) (PK)
* ParentCompany (string)
* ParentCountry (string)
* YearEstablished (int)
* HQCity (string)
