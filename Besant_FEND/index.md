1. HTML
2. CSS
3. JS
4. Bootstrap. -- Tailwind
5. React
6. GitHub


Front-End
1. HTML
2. CSS
3. JS
4. Bootstrap. 
5. React
6. Vuejs
7. Angular
8. Next js

9. PHP


Back-end
1. Database
2. JAVA
3. Python
4. Node js
5. API
6. Express js
7. Spring boot
8. PHP
9. NUxt js


Database
1. SQL
2. Mysql
3. postgresql
4. Oracle
5. MongoDB

w3c-world wide web
website is a collection of webpages

         |  cloud(aws/azure)/local server 
|Frontend      Laptop(Server)    |       Backend
         | Req
------------------>
|
|
|
|         Res
<-----------------

1. static
   some set of content.
   1. set of webpages=5
2. Dynamic
   content updates accordingly you configure.
   1. set of webpages=3


UTF=Unicode transformation format in bits.
8bit= to translate to english
RWd= Responsive web design. =Bootstrap/ tailwind// own code.


sematic tags-header,footer,section...

Attribute:attribute value(eg background color: lightblue , margin,padding, height, width)


1. browser
2. request to server
3. js cntent loading. response reading in client side or server side->CSR-Client side rederening, SSR-Server side rendering
4. html content load with stylings.

API
->Application Program Interface
->Requesting data from server and exepecting response


Webhooks
-> instant data
->doesn't request the server 
-> Servver servers the data


margin/padding:
 20px,10px->top-bottom,right,left
 20px,0px,10px,0px-> bottom,right,bottom,left(clockwise)
 gap->gives same spacing between the wordsfor entire header 


 <ol>(orderlist)->
 <li>
 1.
 2.
 3. ...

 <ul>(unordered list)->
 <li>
 .
 .
 .  ....

 Wb Storage
 1. local
 2. session



 class->  .
 id->   #
 tag->  <tag> 

 ->To link one page to the another we use <a> 
 target="_blank" -> we use this to open on the new page...



 media queries->

 `@media` is a CSS at-rule that is used to apply specific styles based on the characteristics of the
 device or viewport. It allows you to create responsive designs by specifying different styles for
 different screen sizes or devices.
   


   <table>
   <tr>
   <thead>
   <td>

Form Controls:
1. Button
2. Checkbox
3. radio button
4. date
5. time
6. text
7. search



->Save fn,update fn, delete fn

->CRUD - Create, Read, Update, Delete

23/02/26
Cookies are small text files stored in your browser by websites you visit. They are used to store
information about your preferences, login sessions, and other browsing data. The mention of 4kb
likely refers to the typical size limit of cookies, which is around 4 kilobytes. This size limit is imposed to ensure that cookies do not become too large and impact website performance.

cookies = user identity & authentication btn browser and server

webstorage(5mb)-> frontend application state & user preferences

1. loacal storage
2. session storage


local-> 
1. local storage is a web storage feature that allows websites to store data in the browser with no expiration time.
2. This means the data remains available even after the user closes and reopens the browser or the system is restarted.
3. it is typically used to save long-term data such as user preferences, themes, or login tokens.

session->
1. Session storage is also a browser-based storage method,but it only stores data for the duration of a single tab session...
2. once the tab is closed, all session data is automatically deleted.
3. it is useful for storing temporary data like from inputs or navigation steps that don't need to persist beyond the current session.
4. Unlike local storage, session storage is not shared scross tabs - each tab has its own session.

(
  1mb= 1024kb
  no of lines of code= 1000 lines

)
20 pages 4 team members how the plan will be done-
local
1.Local Storage
   - Stores data with no expiration date.
   - Data is not deleted when the browser is closed.
   - Can store up to 5-10MB of data.
   - This means that the data stored in local storage will persist even after the browser is closed and reopened, making it suitable for storing data that needs to be retained across sessions.
   - Typically used for storing user preferences, settings, or any data that needs to persist across sessions.

2.Session Storage
   - useful for storing temporary data that should only persist for the duration of a page session.
   - Once tab is closed, the data stored in session storage is deleted.
   - Stores data for the duration of the page session.
   - Data is deleted when the browser is closed.
   - Can store up to 5MB of data.
   - Unlike local storage ,session storage is cleared when the page session ends, which means that the data is deleted when the browser is closed. This makes session storage ideal for storing temporary data that should not persist across sessions, such as user input or temporary settings. On the other hand, local storage is designed for storing data that needs to persist even after the browser is closed, making it suitable for things like user preferences or cached data.


Git :

- Git is a version control system that allows developers to track changes in their codebase, collaborate with other developers, and manage different versions of their projects. It provides a way to keep a history of changes, revert to previous versions, and work on different branches of code simultaneously. Git is widely used in software development for its efficiency and flexibility in managing code changes.

- Experiment safely , and go back to the previous version if something goes wrong. It also enables collaboration among developers by allowing them to merge their changes and resolve conflicts when working on the same codebase. Git is an essential tool for modern software development, providing a robust and efficient way to manage code changes and collaborate with other developers.
git - Tool for the version control(local machiene)

GitHub:-
website by microsoft to manage and Git repositories online and store 
code in the cloud. It provides a platform for developers to host their code, collaborate with other developers, and manage their projects using Git. GitHub offers features such as issue tracking, pull requests, and code reviews, making it easier for developers to work together on projects and maintain a history of changes. It is widely used in the software development community for open-source projects, private repositories, and collaborative coding efforts.

Git Code Commit 
Push=upload
Pull=download
pop=delete 

git and GitHub difference:- 
Git is a version control system that allows developers to track changes in their codebase, collaborate with other developers, and manage different versions of their projects. It is a tool that can be used locally on a developer's machine to manage code changes and collaborate with others.

GitHub, on the other hand, is a web-based platform that provides hosting for Git repositories. It allows developers to store their code in the cloud, collaborate with other developers, and manage their projects using Git. GitHub offers additional features such as issue tracking, pull requests, and code reviews, making it easier for developers to work together on projects and maintain a history of changes. In summary, Git is a version control system, while GitHub is a platform that provides hosting and collaboration features for Git repositories.

fundamental Commands:
1. git init - Initializes a new Git repository in the current directory.
2. git add <file> - Adds a file to the staging area, preparing it for a commit.
3. git commit -m "message" - Commits the staged changes with a descriptive message.
4. git status - Shows the current status of the repository, including staged and unstaged changes
5. git clone <repository_url> - Clones a remote repository to the local machine.
6. git push - Pushes the committed changes to a remote repository.
7. git pull - Pulls the latest changes from a remote repository to the local machine.
8. git branch - Lists all branches in the repository.
9. git checkout <branch_name> - Switches to a different branch in the repository.
10. git remote add origin <repository_url> - Adds a remote repository to the local Git repository.

to check version in terminal :
git-v

Used daily in real project Commands:
11. git log -View commit history
12. git merge - Merge branches together...


