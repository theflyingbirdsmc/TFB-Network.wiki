# How do you kill a server that's using your port so you can't re-open the server?
The problem: 

![image](https://user-images.githubusercontent.com/6181362/217889275-a8ce8811-9648-4b65-9e36-51ba9a500216.png)

Using the command 

`ps -A | grep java` 

We can find all process that's running java.

The result should look something like this 

![image](https://user-images.githubusercontent.com/6181362/217888525-4f1850a6-ea1c-48fa-9698-398dc756cc30.png)

To kill a process with the Process ID "2077" we do
`kill -9 2077`

(Repeat for multiple servers)