# Panorama Image Stitcher  


## 📌 Abstract  
This project implements an **image stitching system** using classical computer vision methods.  
Given 2 overlapping images from **my trip to Morocco**, the system detects features, aligns them geometrically,  
and blends them into a seamless panorama. Unlike the built-in OpenCV `cv2.Stitcher`, this project  
exposes each stage of the pipeline for learning, debugging, and comparison.  

### Keywords: Panorama stitching, SIFT, homography, image blending, computer vision. 
---

## ✨ Demo  
### Input images  
<p align="left">
  <img src="./demo_images/img_1.jpg" alt="Input 1" width="40%"/>
  <img src="./demo_images/img_2.jpg" alt="Input 2" width="40%"/>
</p>

### Processing steps 
<p align="left">
  <img src="./demo_images/preprocess_1.png" alt="Input 1" width="100%"/>

</p>

### Feature Detection
<p align="left">
  <img src="./demo_images/keypoints_1.png" alt="Input 1" width="40%"/>
  <img src="./demo_images/keypoints_2.png" alt="Input 1" width="40%"/>
  <p>--> Matching Results</p>
  <img src="./demo_images/matches.png" alt="Input 1" width="80%"/>
</p>

### Geometry Alignment
<p align="left">
  <img src="./demo_images/layout.png" alt="Input 1" width="80%"/>
</p>

### Results
<p align="left">
  <p> Without Cropping </p>
  <img src="./demo_images/pano.png" alt="Input 1" width="80%"/>
  <p> With Cropping </p>
  <img src="./demo_images/pano_cropped.png" alt="Input 1" width="80%"/>
</p>


---
