This section will briefly walk through how posenet-similarity process the pose data and calculate the similarity/ distance. Feel free to skip it, if you won't customize your own strategy functions.

Since this package were inspired from the [Move Mirror blog post](https://medium.com/tensorflow/move-mirror-an-ai-experiment-with-pose-estimation-in-the-browser-using-tensorflow-js-2f7b769f9b23), we will recommend you to take a look at it if you would like to know the background stories and some more detailed algorithm introductions.

This section will use the following simplified pose data as an example.
> **NOTE: A standard Posenet output contains 17 keypoints.**
```js
pose1 = {
  "score": 0.429,
  "keypoints": [
    {
      "position": {
        "x": 2,
        "y": 0
      },
      "part": "nose",
      "score": 0.9
    },
    {
      "position": {
        "x": 2,
        "y": 2
      },
      "part": "leftEye",
      "score": 0.9
    },
    {
      "position": {
        "x": 2,
        "y": 0
      },
      "part": "rightEye",
      "score": 0.7
    }
  ]
}

pose2 = {
  "score": 0.134,
  "keypoints": [
    {
      "position": {
        "x": 0,
        "y": 3
      },
      "part": "nose",
      "score": 0.002
    },
    {
      "position": {
        "x": 3,
        "y": 3
      },
      "part": "leftEye",
      "score": 0.999
    },
    {
      "position": {
        "x": 3,
        "y": 0
      },
      "part": "rightEye",
      "score": 0.998
    }
  ]
}
```

## Flatten the pose data
For easier process the pose data, we will transform the position and score of the original pose data into vectors, vectorPoseXY and vectorPoseScores, respectively. The format of the two vectors will be:
```
vectorPoseXY = [x1, y1, x2, y2, ...]
vectorPoseScores = [s1, s2, ...]
```

For the example pose data above, we will get vectors
```
vectorPose1XY = [2, 0, 2, 2, 2, 0]
vectorPose1Scores= [0.9, 0.9, 0.7]

vectorPose2XY = [0, 3, 3, 3, 3, 0]
vectorPose2Scores= [0.002, 0.999, 0.998]
```

## Normalize
To eliminate the differences of sizes, we perform two steps.

First we translate and scale the vectorPoseXY to make all the points within the 1 * 1 region. For the translation, we subtract each x and y from the smallest ones, x_min and y_min, of them.
```js
vectorPoseXY = [x1 - x_min, y1 - y_min, x2 - x_min, y2 - y_min, ...]
```
After subtractions, we divide each x and y by the current largest ones, x_max, y_max.
```js
vectorPoseXY = [x1 / x_max, y1 / y_max, x2 / x_max, y2 / y_max, ...]
```

For the example pose data, we will get vectors after performing translation and scale.
```js
vectorPose1XY = [1, 0, 1, 1, 1, 0]

vectorPose2XY = [0, 1, 1, 1, 1, 0]
```