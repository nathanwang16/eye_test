This project should be a very user-friendly app that simply does one thing: doing the Snellen E test at home. 
Target any type of iphone or ipad. 

Focuses on developing a complete eye sight testing procedure, include:
1. displaying the snellen E symbol the size and shape precisely and accurately on any type of screen (resolution, brightness, color, size)
It's expected that Different devices may have different resolutions and thus may display a image or vector ultimately at a different size. The ultimate size being displaced there should be the only source of truth.
There must be many engineering ways to solve this problem.

2. Using the front camera, Along with an on device computer vision model, To automatically detect whether the contestants points at the same direction as the image, and thus automatically grades the eye test.
For older versions of device, this function can be omitted, and instead another user will have to manually press answer buttons underneath the image. The button underneath should be displayed at all times, even when a vision model is used. There should be an indicator for whether vision model is activated or working. User could turn it off anytime.

3. An algorithm that groups different sizes of the image together to act as a bundle to ultimately grade the contestants eyesight. It should always descend from the largest image, since many contestants have really bad eyesight that they cannot even see the largest one. Then it should gradually descend until user cannot respond correctly. You should also explain verbally how this algorithm works.

There will be no memory or store function for the app, for the sake of simplicity.

Some specific technical difficulties I can imagine:
Being able to accurately display the Snellen image on any screen.
Being able to accurately distinguish which way a person is pointing to, either of his arm or just his hand and finger, using the computer vision model.
Being able to design a reasonable testing procedure and algorithm, that tries to mimic the ones that are done professionally at a hospital. Although this won't be an professional medical app.