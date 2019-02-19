Welcome to the JavaOpenFace wiki!

First, I decided to start the java part, considering the formats of images captured and transferred through jni to cpp are defined by it. The main points of the android part are as follows:
1. grab the camera permission for API 26 or higher
2. Using ImageRead as the surface for camera capturing results
3. reformating the image to bitmap through byte buffer to preview the image
4. transferring the byte array to cpp part as a parameter

Important! Do the CPP part in 32bit linux system!

Most android systems only support 32bit objects, and recompile a already-written-huge CPP program is complex. So I chose the way of compiling the FaceLandmarkImg part into a shared object and do the following work in ubuntu. Android studio can run in linux systems.

As for the java part.
1. generate the header file for the CPP part
2. move jni.h and jni_md.h to the filefolder
3. reimplementing the FaceLandmarkImg.cpp file