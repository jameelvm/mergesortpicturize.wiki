# Merge Sort

## Unsorted Array

![](https://user-images.githubusercontent.com/8707300/46265021-b7399700-c4f0-11e8-8e8a-c3072f90267f.PNG)

## Sorted Array

![](https://user-images.githubusercontent.com/8707300/46265025-c1f42c00-c4f0-11e8-8d33-693742dee8d3.PNG)

### Source Code

`function MergeSort(array) {`
  `var result = Sort(array);`
  `return result;`
`}`

`function Sort(array) {`
  `if (array.length === 1) {`
    `return array;`
  `}`
  `var mid = Math.floor(array.length / 2);`
  `const left = array.slice(0, mid); `
  `const right = array.slice(mid); `
  `return Merge(Sort(left), Sort(right));`
`}`
`function Merge(left, right) {`
  `var result = [], // {7}`
    `leftindex = 0,`
    `rightindex = 0;`
  `while (leftindex < left.length && rightindex < right.length) {`
    `if (left[leftindex] < right[rightindex]) {`
      `result.push(left[leftindex++]);`
    `} else {`
      `result.push(right[rightindex++]);`
    `}`
  `}`
  `while (leftindex < left.length) {`
    `result.push(left[leftindex++]);`
  `}`
  `while (rightindex < right.length) {`
    `result.push(right[rightindex++]);`
  `}`
  `return result;`
`}`