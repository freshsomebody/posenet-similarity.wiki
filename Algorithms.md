This page will briefly walk through how posenet-similarity process the pose data and calculate the similarity/ distance. Feel free to skip it, if you won't customize your own strategy functions.

Since this package were inspired from the [Move Mirror blog post](https://medium.com/tensorflow/move-mirror-an-ai-experiment-with-pose-estimation-in-the-browser-using-tensorflow-js-2f7b769f9b23), we will recommend you to take a look at it if you would like to know the background stories and some more detailed algorithm introductions.

This section will use the following simplified pose data as an example.
> **NOTE: A standard Posenet output contains 17 parts in keypoints.**
```js
const pose1 = {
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
        "x": 3,
        "y": 4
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

const pose2 = {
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

## 1. Flatten the pose data
For easier process the pose data, we will transform the position and score of the original pose data into vectors, vectorPoseXY and vectorPoseScores, respectively. The format of the two vectors will be:
```
vectorPoseXY = [x1, y1, x2, y2, ...]
vectorPoseScores = [s1, s2, ..., sumOfScores]
```
> vectorPoseScores will be changed according to the customWeight option.

> **Note:** The last value of is the sum of all scores

For the example pose data above, we will get vectors
```
vectorPose1XY = [2, 0, 3, 4, 2, 0]
vectorPose1Scores= [0.9, 0.9, 0.7, 2.5]

vectorPose2XY = [0, 3, 3, 3, 3, 0]
vectorPose2Scores= [0.002, 0.999, 0.998, 1.999]
```

## 2. Normalize
To eliminate the differences of sizes, we perform two steps.

First we translate and scale the vectorPoseXY to make all the points within the 1 * 1 region. For the translation, we subtract each x and y from the smallest ones, x_min and y_min, of them.
```js
vectorPoseXY = [x1 - x_min, y1 - y_min, x2 - x_min, y2 - y_min, ...]
```
After subtractions, we divide each x and y by the current largest value, xy_max, in the vector.
```js
vectorPoseXY = [x1 / xy_max, y1 / xy_max, x2 / xy_max, y2 / xy_max, ...]
```

For the example pose data, we will get vectors after performing translation and scale.
```js
vectorPose1XY = [0, 0, 0.25, 1, 0, 0]

vectorPose2XY = [0, 1, 1, 1, 1, 0]
```

After translation and scaling, we further L2 normalize the vectors where each point will be

<img src="https://github.com/freshsomebody/posenet-similarity/blob/master/docs/images/L2Normalization.jpg?raw=true" alt="L2 normalization formula" height="64" />

As the result, the vectorPose1XY and vectorPose2XY of example poses will now be
```js
vectorPose1XY = [0, 0, 0.24253, 0.97014, 0, 0]

vectorPose2XY = [0, 0.5, 0.5, 0.5, 0.5, 0]
```

## 3. Calculate the similarity/ distance
After flattening and normalizing the pose data, we can now calculate the similarity/ distance between the 2 poses. posenet-similarity natively provides 3 strategies:
- cosineSimilarity

<img src="https://github.com/freshsomebody/posenet-similarity/blob/master/docs/images/cosineSimilarity.jpg?raw=true" alt="cosineSimilarity formula" height="60" />

The cosineSimilarity of the example poses will be `0.6063`

- cosineDistance

<img src="https://github.com/freshsomebody/posenet-similarity/blob/master/docs/images/cosineDistance.jpg?raw=true" alt="cosineDistance formula" height="42" />

The cosineDistance of the example poses will be `0.8873`

- weightedDistance (default)

<img src="https://github.com/freshsomebody/posenet-similarity/blob/master/docs/images/weightedDistance.jpg?raw=true" alt="weightedDistance formula" height="72" />

The weightedDistance of the example poses will be `0.5819`

If none of above strategies fit your needs, you can also pass yours to the strategy option of poseSimilarity method. Every strategy function will receive 2 normalized pose position vectors, **vectorPose1XY** and **vectorPose2XY**, from step 2 and 1 score vector, **vectorPose1Scores**, from step 1.