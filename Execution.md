This is how to compile and run the program:
1. Run the command `ssh <user>@ugls.ece.uvic.ca`
2. Run the command `ssh <user>@seng440.ece.uvic.ca`
3. If the repository is not present, use the command `https://github.com/ethan-mcnamara/SENG440-CourseProject.git` to create the directory. Move the directory into the `tmp` folder (the `tmp` folder is above the home page).
4. Choose one of the following commands to compile the code:
```
For Non-optimized: arm-linux-gcc -static -std=c99  -o main.exe main.c -lm
For neon:  /opt/arm/4.3.2/bin/arm-linux-gcc -mfloat-abi=softfp -mfpu=neon -static -std=c99 -o main.exe -O3 main.c -lm
```
5. Run the command `lftp user2@arm`. Password is: `q6coHjd7P`
6. Run the command `put -O ~/McNamaraRicard_SENG440 ~/../../../tmp/SENG440-CourseProject/main.exe` to update executable
7. Exit `lftp`
8. Use command `telnet arm`. Username: `user2` Password: `q6coHjd7P`
9. Enter the directory `cd McNamaraRicard_SENG440`
9. Run the command `chmod +x main.exe`
10. Run the command `./main.exe`
