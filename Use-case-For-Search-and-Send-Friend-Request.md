[Use case For Search and Send Friend Request](https://drive.google.com/open?id=1DpBEgo0ip0CB4DObqbT2kN0t4TXHjKcP)

**Use case Name:** Search
Actor: User
Description:
1. Input Name or something user wants.
2. Check if there is something that match.
3. Go to the desired page.
Exception:
1. No match Found
2. No database connection
Precondition:
1. URL of Found Option hyperlink page.
Postcondition:
1. Successful: Match Found.
2. Unsuccessful: Stay in same page, Need to search with other keyword.
3.Exception : Stay in same page if possible.
 
**Use case Name:** Send Friend Request 
Actor: User
Description:
1. Send Friend Request.
2. See notification of request.
Exception:
1.	Already Friend.
2.	No User found
3.	No database connection
Precondition:
1. URL of Friend Option hyperlink page.
Postcondition:
1. Successful: Friend Request send.
2. Unsuccessful: Stay in same page, Need a valid user.
3.Exception : Stay in same page if possible.

