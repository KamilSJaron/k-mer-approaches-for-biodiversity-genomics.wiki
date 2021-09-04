### welcome to the bash refresher wiki
Today we will be going through some bash bash basics split into 2 parts:
## 1. General bash  

After opening your terminal your command line should look something like this:  
```
[yourname@computer_name ~]$
```  
This is the prompt telling you who you are, what device/server you are on, followed by the '$' sign which lets us know that it is ready for our commands  

**The command line:**  
Just like navigating through folders on your computers finder/file manager on the terminal you can move up and down through your file structure  
BUT just like Maya Angelou says "you cant really know where you're going until you know where you have been"  
  
We can check our current location with the following command:
```
pwd
```  

**Navigating directories:**  
Now we know where we are we can make a new directory (so that we can move around). The 'mkdir' command lets us make a directory  
```
mkdir ohknow
```  
And we can move into this new folder using 'cd' to change directory. 
```
cd ohknow
```
If we want to go back go our previous directory we can do so using relative filepath commands  
```
cd ../
```  
Here the '../' represents moving 'back' or 'up' a directory in our file structure  
You can also give a full filepath to any directory - complete filepaths from the root directory start with a '/'
```
cd /path/to/my/folder/ohknow
```

**Making and moving files:**  
First lets make a file - if we use 'touch' it will make an empty file
```
touch file1
```
  
Then we can move this file between folders using 'mv'
```
mv file1 ../
```
Or back to our 'ohknow' folder
```
cd ../
mv file1 ohknow/
cd ohknow
```

**Loops:**  
For many things in bioinformatics a loop might be helpful - in terms of making, moving or altering files  
Let's add some files to the folder - files2-5

```
for i in {2..5}
do
	#here we will get the loop to 'echo' the variable i so we know what number we are on
	echo ${i}
	touch file${i}
done
```

Now we can use mv to rename them in a loop - adding 'ohknow_' at the beginning of the filename - this time we could use i and the numbers 1-5 but we can also use the wildcard * to specify all files in the current directory './'
```
for file in ./*
do
	echo ${file}
	mv ${file} ohknow_${file}
done
```

**Pattern matching - sed**  

**Pattern matching - grep**  

**Manipulating data frames - awk**  

**Writing a basic script** 

## 2. Working on the cluster  
**Logging on**  

**Submitting a basic script** 

**Running QC on reads** 


## 3. Further reading:

