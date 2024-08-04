# Welcome to the Resolve-Convolution-Sharpen wiki!

**Credits:**

**Convolution matrix code:**

https://github.com/capebulbs/ConvDCTL

**Sharpen algorithm**

https://www.taylorpetrick.com/blog/post/convolution-part3

# Why did I create this?

I recently moved to Davinci Resolve for doing video work. I use a Canon 5D Mark iii camera, which does produce good video but needs sharpening in post (due to the optical low pass filter in place). I tried many different ways, such as using the sharpen tools in the color page or using openFX, but the images all come out muddy. Using superscale is a viable solution for increasing sharpness, but there is a risk for artifacts as the AI is generating new pixels. In addition, this increases the usage of system resources, which can really slow down on older computers or when using multi-track video with complex effects. I just find the latter method overkill for just sharpening video.

When I tried sharpening the video in Premiere Pro using the sharpen effect, the result looks really clear and comparable to what I see of others taking videos using this camera on YouTube. I searched up the type of sharpening algorithm that premiere uses, and found out about how convolution matrices are used to sharpen video. Thus, I reworked ConvDCTL so that I can enter a number to sharpen the video by, rather than working with matrices.

# What can this be useful for?

This plugin can be useful for sharpening soft video from Canon DSLRs, such as from the 5D mark iii. You can try this plugin on other cameras to get a sharper image - I just like the image that this sharpening plugin I created produces. It increases the crispness of the images without nasty halos or muddiness. However, increasing sharpness too much can amplify noise - so it is best to adjust the sharpness factor on a per video basis.

# Tips for shooting video for this plugin using a Canon DSLR

One important thing I realized and learned from many forums is to leave sharpness down and sharpen in post. The in-camera sharpening for me is really nasty and really destroys the image (nasty halos).

The sharpness algorithm is really sensitive to number input. In most cases, 1 is more than enough sharpness - so it is typical to use a decimal input to reduce sharpness further. I wouldn't go above 2 for the input. Also, using a high number such as 10 or 100 creates some really interesting effects which could be used for artistic purposes.

If you enter a negative number, it does not blur the video. It applies an absolute value function so that negative numbers have the same effect as positive ones. The plugin ignores negative signs

# How to use this

Please take a look at the PDF listed in the code page, it contains a how to install guide, software documentation, and cross-comparisons/tests of this sharpening plugin

# Known issues

[Fixed - read the additional document] There is a thin white box surrounding the image (I believe this is only a couple pixels in width). 
