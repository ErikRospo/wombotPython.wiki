## background
Wombot is a free AI generated art tool. It does have a UI, but no way to access the API. This is a solution to this.  
## File structure:
`/project` contains the starting module, the attempts at converting to python. This is generally old, unfeatured code.   
`/using_mod` contains the offshoots of `/project`. this has many sub-projects within it.  
`/using_mod/js` has the most features that are *fully* Javascript. This is not the most featured project, however.  
`/using_mod/sequential` allows for the creation of videos. It works by generating the image based on the previous one. This can still result in chaotic videos.   
`/using_mod/videoMaker` has several methods of creating videos with the Wombot API.  
`/using_mod/videoMaker/GoodVid` was an attempt at synchronizing the video with an existing song, using the lyrics as the prompts.  
`/using_mod/videoMaker/Second Way` results in the best video. Instead of using the technique of using the last image, it use the one about 10 images behind. This results in a smoother video. It also generates many copies of the image in a row, to again smooth out the video.  
`/using_mod/videoMaker/seq` does a similar idea as `/using_mod/sequential`, but interpolates between frames.   