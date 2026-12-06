# Ex05 Image Carousel
## Date: 30/11/2026
## RegNo.: 212224040106

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
### App.jsx
```
import { useState } from "react";
import "./App.css";

function App() {
  const images = [
    "src/1.jpg",
    "src/2.jpg",
    "src/3.jpg"
  ];

  const [index, setIndex] = useState(0);

  function next() {
    setIndex((index + 1) % images.length);
  }

  function prev() {
    setIndex((index - 1 + images.length) % images.length);
  }

  return (
    <div className="carousel">
      <h1>Image Carousel</h1>

      <img src={images[index]} alt="Slide" />

      <div>
        <button onClick={prev}>Previous</button>
        <button onClick={next}>Next</button>
      </div>
    </div>
  );
}

export default App;
```
### App.css
```
body {
    background: rgb(255, 255, 255);
    font-family: Arial;
    text-align: center;
}

.carousel {
    margin: 50px auto;
    max-width: 500px;
}

h1 {
    font-size: 32px;
    line-height: 1.3;
}

img {
    width: 100%;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}

button {
    background: black;
    color: white;
    padding: 10px 20px;
    margin: 10px;
    border: none;
    cursor: pointer;
}
h1 {
    color: black;
    font-size: 32px;
    line-height: 1.3;
    text-align: center;
}
```
## OUTPUT
![alt text](1.png)
![alt text](2.png)
![alt text](3.png)

## RESULT
The program for creating Image Carousel using React is executed successfully.
