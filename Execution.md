This is how to compile and run the program:
1. `ssh <user>@ugls.ece.uvic.ca`
2. `ssh <user>@seng440.ece.uvic.ca`
3. If the repository is not present, use the command `https://github.com/ethan-mcnamara/SENG440-CourseProject.git` to create the directory. Move the directory into the `tmp` folder (the `tmp` folder is above the home page).
4. Choose one of the following commands to compile the code:  \
```arm-linux-gcc -static -std=c99  -o main.exe main.c```  \
```/opt/arm/4.3.2/bin/arm-linux-gcc -mfloat-abi=softfp -mfpu=neon -static -std=c99 -O3 -o main.exe main.c```

5. `lftp user2@arm`.
6. `q6coHjd7P`
7. `put -O ~/McNamaraRicard_SENG440 ~/../../../tmp/SENG440-CourseProject/main.exe`
8. `exit`
9. `telnet arm`.
10. `user2` 
11. `q6coHjd7P`
12. `cd McNamaraRicard_SENG440`
13. `chmod +x main.exe`
14. `./main.exe`
