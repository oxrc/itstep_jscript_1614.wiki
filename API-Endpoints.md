# User endpoints

1.  URL QUERY: '/user/new'    
    GIVEN RESULT: form for creating new user    

2.  URL QUERY: '/user/list?page=<page value>'    
    GIVEN RESULT: list of users by the page (ERROR: if no page found we print error)    

3.  URL QUERY: '/user/view?id=<id value>'    
    GIVEN RESULT: single user according to his id (ERROR: if no user with current id found we print error)    
    EXAMPLE: '/user/view?id=15' -> First Name: Tim; Second Name: Pavlov; Age: 17; Phone: 079115242

4.  URL QUERY: '/user/search?name=<name value>'    
    GIVEN RESULT: search user by his name (ERROR: if no user with current name found)    
    EXAMPLE: '/user/search?name=Tim' -> Tim Pavlov, Tim Shustov, Tim Cook

5.  URL QUERY: '/user/edit?id=<id>&firstName=<firstName>&lastName=<lastName>&age=<age>&phone=<phone>'     
    GIVEN RESULT: update user according to his id, firstName, lastName, age, phone (ERROR: if no user found we print error)    
    EXAMPLE: '/user/edit?id=15&firstName=Tim&secondName=Jigalov&age=17&phone=068380569' -> User data edited

6.  URL QUERY: '/user/delete?id=<id>'    
    GIVEN RESULT: delete user (ERROR: if no user found we print error)    
    EXAMPLE: '/user/delete?id=15' -> User Tim Pavlov, 17 years-old deleted    

# Interest endpoints

1.  URL QUERY: '/interest/new'    
    GIVEN RESULT: returns menu for creating new interest    

2.  URL QUERY: '/interest/view?id=<id>'    
    GIVEN RESULT: single interest with id (ERROR: if no interest found we print error)    
    EXAMPLE '/interest/view?id=15' -> Плавание    

3.  URL QUERY: '/interest/search?q=<query value>'    
    GIVEN RESULT: description searching interest by substring(ERROR: if no interest found we print error)    
    EXAMPLE: 'interest/search?q=а' -> Плавание, Аэробика и т.д.    

4.  URL QUERY: '/interest/edit?id=<id>&description=<description>'    
    GIVEN RESULT: update new interest (ERROR: if no interest found we print error)    
    EXAMPLE: '/interest/edit?id=15description=Танцы' -> Interest edited    

5.  URL QUERY: '/interest/delete?id=<id>'    
    GIVEN RESULT: delete interest with id (ERROR: if no interest found we print error)    
    EXAMPLE: '/interest/delete?id=15' -> Interest deleted    

