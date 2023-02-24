# How do you kill a server that's using your port so you can't re-open the server?
The problem: 

![image](https://user-images.githubusercontent.com/6181362/217889275-a8ce8811-9648-4b65-9e36-51ba9a500216.png)

Using the command 

`pkill -f 'java -jar'` 

We can kill all process that's running java, and you should be able to start the servers agian.