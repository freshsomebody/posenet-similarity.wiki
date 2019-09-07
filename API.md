Welcome to the API page. Here will guide you through each API of posenet-similarity detailedly.

## poseSimilarity(pose1, pose2[, options]): number
As the main and entry method of this package, it accepts 2 pose objects which were the predictive results from [tfjs PoseNet](https://github.com/tensorflow/tfjs-models/tree/master/posenet) and returns a numeric value of the similarity or distance between them.
```js
import { poseSimilarity } from 'posenet-similarity';

// calculate with the default strategy
const weightedDistance = poseSimilarity(pose1, pose2);
```
Some optional features can be specified by the third parameter, options, and we will cover them below.

### options
```js
{
  strategy: string | Function,
  customWeight: {
    mode: string,
    scores: Object | number[]
  }
}
```

#### strategy: string | Function
Without specifying a strategy, posenetSimilarity uses weightedDistance to calculate the distance between pose1 and pose2 in default, but you can still choose to use other build-in or your own algorithms by setting this strategy option.

It accepts string and Function types of inputs. When using string, strategy accepts **'weightedDistance'**, **'cosineDistance'** or **'cosineSimilarity'**.
```js
// use weightedDistance
const weightedDistance = posenetSimilarity(pose1, pose2, { strategy: 'weightedDistance' });

// use cosineDistance
const cosineDistance = posenetSimilarity(pose1, pose2, { strategy: 'cosineDistance' });

// use cosineSimilarity
const cosineSimilarity = posenetSimilarity(pose1, pose2, { strategy: 'cosineSimilarity' });
```

If none of above algorithms suit your needs, you can pass your own strategy function. poseSimilarity will normalize the poses before passing to your strategy function, so you only need to focus on how to compare the two poses.
```js
function myStrategy(vectorPose1XY, vectorPose2XY, vectorPose1Scores) {
  // ...
}

const myCalculation = posenetSimilarity(pose1, pose2, { strategy: myStrategy });
```

#### customWeight: Object
```js
customWeight: {
  mode: string,
  scores: Object | number[]
}
```
When using weighted strategies, e.g., weightedDistance, the weights are the confident scores of each keypoint in default. However, you can manipulate the scores by setting customWeight option, and it can be useful when you want to emphasize some keypoints.
> NOTE: Only weighted strategies, e.g., weightedDistance, and the third parameter passed to your own strategy function will be affected by the changes made by customWeight.

customWeight requires **mode** and **scores** properties. mode accepts **'multiply'**, **'replace'** or **'add'** which decides how you manipulate the original scores, and you must specified a mode when setting the customWeight option.
- **'multiply'** mode will multiply the original keypoint scores by your custom scores.
- **'replace'** mode will replace the original keypoint scores with your custom scores.
- **'add'** mode will sum up the original keypoint scores and your custom scores.

Your custom scores can be set in the **scores** property which accepts an Object or number[].
- When giving an Object, the keys are the [part names of keypoints](https://github.com/tensorflow/tfjs-models/tree/master/posenet#keypoints) to be modified, and values are numbers to manipulate the original scores, e.g., { nose: 0.1, leftEye: 0.2 } will only modify the scores of nose and leftEye.
- When giving a number[], the elements are numbers to manipuate the original scores and their indexes are corresponded with [ids of keypoints](https://github.com/tensorflow/tfjs-models/tree/master/posenet#keypoints), e.g., [0.1, 0.2] will only modify the scores of nose and leftEye.

Let's take a look at a simple example. Assume we have a simplified set of keypoints as below.
```js
[
  {
    "position": {
      "y": 1,
      "x": 1
    },
    "part": "nose",
    "score": 0.1
  },
  {
    "position": {
      "y": 2,
      "x": 2
    },
    "part": "leftEye",
    "score": 0.2
  },
  {
    "position": {
      "y": 3,
      "x": 3
    },
    "part": "rightEye",
    "score": 0.3
  }
]
```
The results of modified scores in different modes will be:
```js
/*
{
  customWeight: { mode: 'multiply', scores: { leftEye: 2} }
             or { mode: 'multiply', scores: [1, 2] }
}
*/

[
  {
    "position": {
      "y": 1,
      "x": 1
    },
    "part": "nose",
    "score": 0.1
  },
  {
    "position": {
      "y": 2,
      "x": 2
    },
    "part": "leftEye",
    "score": 0.4 // 0.2 * 2
  },
  {
    "position": {
      "y": 3,
      "x": 3
    },
    "part": "rightEye",
    "score": 0.3
  }
]
```

```js
/*
{
  customWeight: { mode: 'replace', scores: { leftEye: 2} }
             or { mode: 'replace', scores: [0.1, 2] }
}
*/

[
  {
    "position": {
      "y": 1,
      "x": 1
    },
    "part": "nose",
    "score": 0.1
  },
  {
    "position": {
      "y": 2,
      "x": 2
    },
    "part": "leftEye",
    "score": 2 // replaced by 2
  },
  {
    "position": {
      "y": 3,
      "x": 3
    },
    "part": "rightEye",
    "score": 0.3
  }
]
```

```js
/*
{
  customWeight: { mode: 'add', scores: { leftEye: 2} }
             or { mode: 'add', scores: [0, 2] }
}
*/

[
  {
    "position": {
      "y": 1,
      "x": 1
    },
    "part": "nose",
    "score": 0.1
  },
  {
    "position": {
      "y": 2,
      "x": 2
    },
    "part": "leftEye",
    "score": 2.2 // 0.2 + 2
  },
  {
    "position": {
      "y": 3,
      "x": 3
    },
    "part": "rightEye",
    "score": 0.3
  }
]
```