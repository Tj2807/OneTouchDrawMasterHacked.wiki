## Here are the details about what each file does:

* eulerGraph.m : The file contains the algorithm for printing the Euler's Circuit and Euler's Path.

* inputGraph.m : This File provides the input to first file.This is kept separate for testing purpose.It automatically takes the input from next file in case not run separately.

* OneTouchDraw.m : This file contains the image processing algorithm for processing the screenshots and producing the graph input to the file inputGraph.m . This file also annotates the vertices so that the annotated image can be used for testing.

* showAnnotatedImg.m : File contains the function required to annotate the image.This function is called in above file.

* thresh_tool.m : Another file containing function for Image Processing.Is called within the first Image processing file.

* findColor.m : This function file takes RGB values of a pixel and gives color of that pixel as a character. Used to find colors of lines and circles in OneTouchDraw.m file.

***startGamePlay.m** : This file sets up ADB connection. After setting up the ADB connection with the android device, this m- file must be called to start the game.