# Ex 05 Image Carousel
## Date: 28.11.2026
## AKASH G 212225040068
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

### app.jsx:
```
import React, { useState, useEffect } from "react";

function App() {
  const images = [
    "/images/image1.svg",
    "/images/image2.svg",
    "/images/image3.svg"
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  function nextImage() {
    setCurrentIndex((currentIndex + 1) % images.length);
  }

  function previousImage() {
    setCurrentIndex((currentIndex - 1 + images.length) % images.length);
  }

  useEffect(() => {
    const timer = setInterval(() => {
      setCurrentIndex((index) => (index + 1) % images.length);
    }, 3000);

    return () => clearInterval(timer);
  }, [images.length]);

  return (
    <div className="container">
      <h1>Image Carousel</h1>
      <div className="carousel">
        <img src={images[currentIndex]} alt={"Slide " + (currentIndex + 1)} />
        <div className="controls">
          <button onClick={previousImage}>Previous</button>
          <span>{currentIndex + 1} / {images.length}</span>
          <button onClick={nextImage}>Next</button>
        </div>
      </div>
    </div>
  );
}

export default App;
```

### main.jsx:
~~~
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./style.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
~~~
### style.css:
```
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f2f4f8;
}

.container {
  text-align: center;
  padding: 35px 15px;
}

h1 {
  color: #222;
}

.carousel {
  width: min(650px, 95%);
  margin: 25px auto;
  padding: 15px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 3px 12px rgba(0, 0, 0, 0.15);
}

.carousel img {
  display: block;
  width: 100%;
  height: 340px;
  object-fit: cover;
  border-radius: 8px;
}

.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 22px;
  margin-top: 18px;
}

button {
  padding: 10px 18px;
  border: none;
  border-radius: 6px;
  background: #2457a6;
  color: white;
  cursor: pointer;
  font-size: 15px;
}

button:hover {
  background: #173d78;
}

.controls span {
  font-weight: bold;
}
```


## OUTPUT :

<img width="1440" height="900" alt="Screenshot 2026-11-28 at 2 46 38 PM" src="https://github.com/user-attachments/assets/88ab21c0-7b70-49b8-9a93-1cb280626f2a" />
<img width="1440" height="900" alt="Screenshot 2026-11-28 at 2 46 43 PM" src="https://github.com/user-attachments/assets/20463a8a-3600-4084-9a50-e0a179299353" />
<img width="1440" height="900" alt="Screenshot 2026-11-28 at 2 46 50 PM" src="https://github.com/user-attachments/assets/ec2f7783-c299-4bcb-9b74-69fd392b95e6" />
<img width="1440" height="900" alt="Screenshot 2026-11-28 at 2 46 57 PM" src="https://github.com/user-attachments/assets/cbda3d1f-c809-40bd-8d8b-4d294887bc2e" />

## RESULT
The program for creating Image Carousel using React is executed successfully.
