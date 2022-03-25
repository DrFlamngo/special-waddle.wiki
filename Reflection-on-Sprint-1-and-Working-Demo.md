# A breakdown of the journey across Sprint 1.


## Task 1. Is the app functioning: see backlog

Our first priority was to check and see if it was possible to do this project using PHP to MongoDB
First we installed the baseline code needed to connect with the PHP driver we loaded into XAMPP.
This was done with the program called Composer.<br>
https://github.com/DrFlamngo/special-waddle/projects/1#card-79307597

Next, We added demo.php which checks to see if a mongo query could be run and displayed in localhost.
![](https://user-images.githubusercontent.com/97260107/160054290-b4ec7663-fa71-4735-bc3c-799f7c106280.png)<br>

After this victory, we added dbconnect.php which tests the ability of php to search a mongo document.<br>
https://github.com/DrFlamngo/special-waddle/projects/1#card-79391113<br>
![](https://user-images.githubusercontent.com/97260107/160054335-4b38e610-ddb2-4243-8890-ba612704fbf1.png)


## Task 2. Does the app compare entries to the database?

First we needed to create an html with forms that would allow users to enter 5 different forms.
The forms would then inject the strings of the movies entered into a search script on compare.php.<br>
https://github.com/DrFlamngo/special-waddle/projects/1#card-79395070<br>

At this point, we would insert compare.php which contains the search script explained above.<br>
https://github.com/DrFlamngo/special-waddle/projects/1#card-79180570<br>

Upon testing we discovered that Mongodb returns a file type called Binary JSON. This file type is not liked by many servers. We proceeded to add functions called json_encode and json_decode. These return the final data as a normal json data type.<br>
https://github.com/DrFlamngo/special-waddle/projects/1#card-79397891<br>
![](https://user-images.githubusercontent.com/97260107/160054309-183b91d5-0efa-4759-9a3c-bd6c162e499b.png)<br>

## Task 3. Does the app allow you to add your entries to the database? 
For the first part, we added another html form that would allow users to insert their name and five different movies. This would connect to add.php.<br>
https://github.com/DrFlamngo/special-waddle/projects/1#card-79180554<br>

This is where we added add.php containing the insert function necessary to initialize in Mongo.<br>
https://github.com/DrFlamngo/special-waddle/projects/1#card-79180578<br>

![](https://user-images.githubusercontent.com/97260107/160054304-05cce849-39de-4de5-81bb-cbb3ed85cee8.png)<br>
We created a function to iterate through the search results returned and display the names of users who shared similar movie interests. This function is in matches.php<br> 
https://github.com/DrFlamngo/special-waddle/projects/1#card-79569880<br>
 













## Task 4. Does the information display properly?

HTML and CSS were added to the index page.<br>  https://github.com/DrFlamngo/special-waddle/projects/1#card-79392186<br>








After we entered the CSS file this is what our webpage started to look like.<br>
![](https://user-images.githubusercontent.com/97260107/160055260-5f021dca-52a8-4c2e-abaf-f92468e79402.png)<br>
Our next step was to make sure that our information would display properly. As shown below, we entered the following movies against the static database, and it returned the following matches.<br>
![](https://user-images.githubusercontent.com/97260107/160054401-b0a10b20-af42-4c92-b40a-cba37d22b730.png)<br>
![](https://user-images.githubusercontent.com/97260107/160054442-1bc96305-d89c-4cd5-b82c-d0df4afea78b.png)<br>
