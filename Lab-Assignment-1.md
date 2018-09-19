                                          Python Programming
                                           Lab Assignment-1
 
**Team ID: 5** <br>
Partner 1: Archana Reddy Basani, Class ID: 5 <br>
Partner 2: Sree Prathyusha Nomula, Class ID: 21 <br>
 [Youtube](https://youtu.be/GQObDvTZHPs)<br>
**Introduction:** <br>

In this lab assignment, we have worked on:
1.	Searching a string and finding the first non-repeated characters in the string
2.	Removing the content in file1 which is inside file2
3.	The list of students attending “python” but not “web applications”
4.	Programming for the hospital admission system
5.	Programming a code which downloads the html webpage containing a table using Request library and then parsing the page using the beautifulsoup library.

**Objectives:** <br>
Applying dictionaries, arrays, and iterations in strings for finding the first non-repeated characters in the string.<br>
Applying splitting, reading, looping for the files in order to remove the content in file 1 which is inside file 2.<br>
Applying subtraction rule to get list of students in one class.<br>
Applying special built-in methods to create the Hospital Admission system.<br>

**Approaches:**<br>
We used classes, constructors, inheritance and multiple inheritance and also created instances for all the classes and created a relationship between them in creating the hospital admission system.<br>
We have downloaded the html webpage which contains a table and parsed it using beautifulsoup library.<br>

**Workflow:** <br>
_**Question 1:**_ <br>
We used dictionary to store the counts of each character in string input and then an array to store the orders of characters. We will iterate the array to check the first character whose count is 1 and returning the first character if it’s count is <br>
1. If there are no repeated characters, it will automatically return no repeated characters in the string.<br>
Code snippet:
 ![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/1.jpeg?raw=true)
 Output:
  ![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/1%20output.jpeg?raw=true)

**Question 2:**
Taking the two text files, opening the second file and splitting the file and reading it using file2WordsList = f.read().lower().split() <br>
Also the words list in file 1 is given as <br>
file1WordsList = f.read().split()  and open it through the write access.

And then we use looping file 1 list and check whether file 1 is present in file 2

Code snippet:
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/2.jpeg?raw=true)

Output:
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/2%20output.jpeg?raw=true)

**Question 3:**

In this, taking the two lists of students who are attending ‘python, and ‘web applications’ and prints the list of students who are attending only ‘python’ using subtraction rule.
<br>
Code snippet:
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/3.jpeg?raw=true)
 
Output:
 ![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/3%20output.jpeg?raw=true)

**Question 4:**

In this, we have taken 6 classes hospital, doctor, patient, clerk, nurse, book and also used __init__ constructor in all the classes. We took subclasses which inherits the main class hospital properties and calls the super class constructor and also used self in order to map the parameters. Used multiple inheritance for the class book by taking the classes patient and nurse. Finally, we defined the list and append the objects by creating instances of all the classes.

Code snippet:
 
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/4.jpeg?raw=true)
 <br>
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/4%20continuation.jpeg?raw=true)
<br>
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/4%20cont.jpeg?raw=true)
<br>
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/4%20print.jpeg?raw=true)

 <br>

Output:

  ![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/4%20output.jpeg?raw=true)
<br>
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/4%20output%202.jpeg?raw=true)
<br>
**Question 5:**

In this, we are importing the url using request library and assign a link to the variable and open the link and converts it in to html using
<br>
soup = BeautifulSoup(getLink,  "html.parser") and prints the header for the wiki page and goes to the table and collects data from the class and loop all elements in tr tags.
<br>
Code snippet:
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/5.jpeg?raw=true)
 

Output:
 
![](https://github.com/ArchanaBasani/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab%201/Documentation/5%20output.jpeg?raw=true)
