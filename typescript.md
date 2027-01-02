### 9. Palindrome Number

```ts
function isPalindrome(x: number): boolean {
    if(x<0) return false 
    const arrayofx = x.toString().split('');
    const lenghtOfArrayofX = arrayofx.length;
    for (let i = 0 ; i< lenghtOfArrayofX;i++) {
        const left = arrayofx[i];
        const right = arrayofx[(lenghtOfArrayofX - 1)- i]
        if(left !== right) return false
    }
    return true
};
```

### 1464. Maximum Product of Two Elements in an Array

```ts
function maxProduct(nums: number[]): number {
    const numLength = nums.length;
    const possiblePair = [];
    let max = 0;

    for(let i = 0 ; i<numLength;i++) {
        const num = nums[i]
        for(let j= i+1; j<numLength;j++) {
            possiblePair.push([num , nums[j]])
        }
    }

    for(let pp of possiblePair) {
        const left = pp[0] 
        const right = pp[1]
        const productValue = (left-1)*(right-1)
        if(max<productValue) {
            max = productValue
        }
    }
    return max;
};
```

```ts
function maxProduct(nums: number[]): number { 
    if(nums.length<2) return 0;
    nums.sort((a : number , b: number) => b - a);
    return (nums[0] - 1) * (nums[1] -1);
}
```

### 3731. Find Missing Elements

```ts
function findMissingElements(nums: number[]): number[] {
    if(nums.length < 1 ) return [];

    let min = nums[0];
    let max = 0;
    const elementPresenSet = new Set();
    const missingNumber = [];

    for(let i = 0 ;i < nums.length; i++) {
        const num = nums[i];
        elementPresenSet.add(num)
        if(max < num ) max = num;
        if(num < min) min = num
    }
    
    for(let i = min; i < max; i++ ) {
        if(!elementPresenSet.has(i)) {
            missingNumber.push(i)
        }
    }
    return missingNumber
    
};
```

### 58. Length of Last Word

```ts
function lengthOfLastWord(s: string): number {
    const words = s.replace(/\s+/g , " ").split(' ');
    console.log(words);
    const lastWord = words[words.length - 1] ? words[words.length - 1] : words[words.length - 2];
    return lastWord.length;
    
};
```

### 263. Ugly Number

```ts
function isUgly(n: number): boolean {
    if(n <1) return false;
    let num = n;
    while(num >= 2) {
        if(num%2 === 0) num /= 2;
        else if(num%3 === 0) num /= 3;
        else if(num%5 === 0) num /= 5;
        else return false;
    }
    return true;
    
};
```

### 509. Fibonacci Number

```ts
function fib(n: number): number {
    if(n===0) return 0;
    if(n===1) return 1;
    return fib(n -1) + fib(n-2);
};
```

### 344. Reverse String

```ts
function reverseString(s: string[]): void {
    if(s.length < 1) return ;
    let left = 0 ; 
    let right = s.length -1;
    
   while(left < right) {
        const val =  s[left];
        s[left] = s[right];
        s[right] = val
        left++;
        right --;
   }
};
```

### 3760. Maximum Substrings With Distinct Start

```ts
function maxDistinct(s: string): number {
    return new Set(s.split('')).size
};
```

### 3069. Distribute Elements Into Two Arrays I

```ts
function resultArray(nums: number[]): number[] {
    const arr1 = [];
    const arr2 = [];
    for(let i = 0; i<nums.length; i++) {
        const num = nums[i];
        let arr1LastNum = arr1[arr1.length - 1]
        let arr2LastNum = arr2[arr2.length - 1]
        if(arr1LastNum === undefined) {
            arr1.push(num);
            continue;
        }

        if(arr2LastNum === undefined) {
            arr2.push(num);
            continue;
        }

        if(arr1LastNum > arr2LastNum) arr1.push(num);
        else arr2.push(num);
    }

    return [...arr1 , ...arr2]
};
```

### 3718. Smallest Missing Multiple of K

```ts
function missingMultiple(nums: number[], k: number): number {
    const number = new Set(nums);
    for(let i= 1 ; i<=nums.length;i++) {
        const reqNum = k*i;
        if(!number.has(reqNum)) return reqNum;
    }
    return k * (nums.length + 1)
};
```

### 258. Add Digits

```ts
function addDigits(num: number): number {
    if(num<10) return num;
    return addDigits(num.toString().split('').reduce((a,b) => Number(a)+Number(b) , 0))
};
```



### 48. Rotate Image

```ts
function rotate(matrix: number[][]): void {
    const rotatedMatrix = [];

    for (let i = 0; i < matrix.length; i++) {
        const row = [];
        for (let j = 0; j < matrix.length; j++) {
            row.push(matrix[j][i])
        }
        rotatedMatrix.push(row.reverse())
    }

    for (let i = 0; i < matrix.length; i++) {
        for (let j = 0; j < matrix.length; j++) {
            matrix[i][j] = rotatedMatrix[i][j]
        }
    }
};
```

### 383. Ransom Note

```ts
function canConstruct(ransomNote: string, magazine: string): boolean {
    const magazineCharCount = new Map();

    for(let i = 0 ; i< magazine.length; i++) {
        if(magazineCharCount.has(magazine[i])) {
            magazineCharCount.set(magazine[i] , magazineCharCount.get(magazine[i]) + 1);
        } else {
            magazineCharCount.set(magazine[i] , 1)
        }
    }

    for(let i = 0 ; i< ransomNote.length; i++) {
        if(magazineCharCount.has(ransomNote[i]) && magazineCharCount.get(ransomNote[i]) > 0 ) {
            magazineCharCount.set(ransomNote[i] , magazineCharCount.get(ransomNote[i]) - 1);
        }else {
            return false;
        }

    }
    return true;
};
```

### 27. Remove Element

```ts
function removeElement(nums: number[], val: number): number {
    let k = 0;

    for (let i = 0; i < nums.length; i++) {
        if (nums[i] !== val) {
            nums[k] = nums[i];
            k++;
        }
    }

    return k;
}
```

### 3895. Count Digit Appearances

```ts
function countDigitOccurrences(nums: number[], digit: number): number {
    let digitCount = 0;
    const digitStr = digit.toString();
    for(let char of nums.join('')) {
        if(char === digitStr) digitCount++;
    }
    return digitCount;
};
```

### 26. Remove Duplicates from Sorted Array

```ts
function removeDuplicates(nums: number[]): number {
    let filledIndex = 1;

    for (let i = 1; i < nums.length; i++) {
        if (nums[i] !== nums[filledIndex - 1]) {
            nums[filledIndex] = nums[i];
            filledIndex++;
        }
    }

    return filledIndex;
}
```

### 179. Largest Number

```ts
function largestNumber(nums: number[]): string {
    const largestValue = nums.sort((a, b) => {
        const ab = a.toString() + b.toString();
        const ba = b.toString() + a.toString();

        return ba.localeCompare(ab);
    }).join('');
    return largestValue[0] !== '0' ? largestValue : '0'

};
```

### 3875. Construct Uniform Parity Array I

```ts
function uniformArray(nums1: number[]): boolean {
    const num2Even = [];
    const num2Odd = [];
    for (let i = 0; i < nums1.length; i++) {
        const num = nums1[i];
        if (num % 2 === 0) {
            num2Even.push(num);
            for (let j = 0; j < nums1.length; j++) {

                if (i === j) continue;

                if ((num - nums1[j]) % 2 !== 0) {
                    num2Odd.push(num - nums1[j])
                    break;
                };
            }

        }
        else {
            num2Odd.push(num);
            for (let j = 0; j < nums1.length; j++) {
                if (i === j) continue;
                if ((num - nums1[j]) % 2 === 0) { num2Even.push(num - nums1[j]); break }
            }
        }
    }
    return nums1.length === num2Even.length || nums1.length === num2Odd.length ? true : false

};
```

### 13. Roman to Integer

```ts
function romanToInt(s: string): number {
    let num = 0;
    const romanRepresentation = {
        "I": 1,
        "V": 5,
        "X": 10,
        "L": 50,
        "C": 100,
        "D": 500,
        "M": 1000
    }

    for (let i = s.length - 1; i >= 0; i--) {
        if (romanRepresentation[s[i]] < romanRepresentation[s[i + 1]]) {
            num = num - romanRepresentation[s[i]];
        } else {
            num = num + romanRepresentation[s[i]];
        }
    }

    return num;
};
```

### 3903. Smallest Stable Index I

```ts
function firstStableIndex(nums: number[], k: number): number {
    let max = -Infinity;

    for(let i = 0 ; i< nums.length ; i++) {
        if(nums[i] > max) max = nums[i];
        let min = Math.min(...nums.slice(i))

        if((max - min) <= k) return i;
    }
    return -1;
};
```

### 3904. Smallest Stable Index II

```ts
function firstStableIndex(nums: number[], k: number): number {
    let max = -Infinity;
    let min = Math.min(...nums);

    if(nums.length === 1 && nums[0] ===0) return 0; 

    for(let i = 0 ; i<nums.length; i++) {
        if(max < nums[i]) max = nums[i];
        if(nums[i] === min) min = null;
        if(!((max - k) <= nums[i])) continue;
        if(!min) min = Math.min(...nums.slice(i));
        if((max - min ) <= k) return i;
    }
    return -1;
};
```

### 342. Power of Four

```ts
function isPowerOfFour(n: number): boolean {
    if (n <= 0) return false;

    while (n % 4 === 0) {
        n /= 4;
    }

    return n === 1;
}
```

### 75. Sort Colors

```ts
/**
 Do not return anything, modify nums in-place instead.
 */
function sortColors(nums: number[]): void {
    if(nums.length <= 1) return;
    const obj = {
        0 : 0,
        1 : 0 ,
        2 : 0
    }
    for(let i= 0 ; i<nums.length; i++){
        obj[nums[i]] = obj[nums[i]] + 1
    }
    
    const keys = Object.keys(obj).filter((key) => obj[key] >= 1);
    let sort = 0;

    for(let i= nums.length; i>0; i--){
        if( ((nums.length) - (obj[keys[keys.length-1]] + sort )) === i) {
            sort = sort + obj[keys[keys.length-1]];
            keys.pop();
            }
                nums[i - 1] = Number(keys[keys.length-1]);


    }

};
```


### 3870. Count Commas in Range

```ts
function countCommas(n: number): number {
    if(n<999) return 0;
    return n-999;
};
```

### 3871. Count Commas in Range II

```ts
function countCommas(n: number): number {
    if (n < 999) return 0;
    let commaCount = 0;

    if (n >= 999999999999999) {
        commaCount = commaCount + 5 * (n - 999999999999999);
        n = 999999999999999;
    }


    if (n >= 999999999999) {
        commaCount = commaCount + 4 * (n - 999999999999);
        n = 999999999999;
    }

    if (n >= 999999999) {
        commaCount = commaCount + 3 * (n - 999999999);
        n = 999999999;
    }

    if (n >= 999999) {
        commaCount = commaCount + 2 * (n - 999999);
        n = 999999;
    }

    if (n >= 999) {
        commaCount = commaCount + 1 * (n - 999);
        n = 999;
    }

    return commaCount;
};
```

### 231. Power of Two

```ts
function isPowerOfTwo(n: number): boolean {
    if(n <= 0) return false;
    if(n=== 1) return true;
    
    for(let i = 1; i<n; i++) {
        if(Math.pow(2 , i) === n) return true;
        if(Math.pow(2 , i) > n) return false;
    }    
};
```

### 17. Letter Combinations of a Phone Number

```ts
function letterCombinations(digits: string): string[] {
    const phone_board = {
        1: [], 2: ['a', 'b', 'c'], 3: ['d', 'e', 'f'],
        4: ['g', 'h', 'i'], 5: ['j', 'k', 'l'], 6: ['m', 'n', 'o'],
        7: ['p', 'q', 'r', 's'], 8: ['t', 'u', 'v'], 9: ['w', 'x', 'y', 'z']
    }

    let prevComb = [""];

    for(let i = 0 ; i<digits.length;i++) {
        const currentComb = [];
        for(let char of phone_board[digits[i]]) {
            for(let cc of prevComb) {
                currentComb.push(cc+char)
            }
        }
        prevComb = currentComb;
    }
    return prevComb;
};
```

### 155. Min Stack

```ts
class MinStack {
    _min = Infinity;

    stack: { val: number, min: number }[];

    constructor() {
        this.stack = [];
    }

    push(value: number): void {
        this._min = Math.min(this._min, value);
        this.stack.push({ val: value, min: this._min });
    }

    pop(): void {
        if (this.isEmpty()) {
            return;
        }
        this.stack.pop();
        if(this.isEmpty()) this._min = Infinity;
        else this._min = this.getMin();
    }

    top(): number {
        if (this.isEmpty()) return;
        return this.stack[this.stack.length - 1].val;
    }

    getMin(): number {
        if (this.isEmpty()) return;
        return this.stack[this.stack.length - 1].min;
    }

    isEmpty(): boolean {
        return this.stack.length === 0;
    }
}


/**
 * Your MinStack object will be instantiated and called as such:
 * var obj = new MinStack()
 * obj.push(value)
 * obj.pop()
 * var param_3 = obj.top()
 * var param_4 = obj.getMin()
 */
```

### 69. Sqrt(x)

```ts
function mySqrt(x: number): number {
    if (x === 0) return 0;
    if (x <= 3) return 1;

    let num = 1;

    for (let i = 2; i <= x; i++) {
        // If (x / i) / i is less than 1, it means i * i > x
        if (((x / i) / i) < 1) {
            return num; // Return the last valid 'i' stored in num
        }
        
        num = i; // Update the closest valid integer square root
    }
    
    return num;
}
```

### 819. Most Common Word

```ts
function mostCommonWord(paragraph: string, banned: string[]): string {
    const wordWithOccurancesount = new Map();

    const bannedWord = new Set(banned);

    for (let w of paragraph.split(/[,.!?;'\s]+/)) {
        let word = w.toLowerCase();
        if (bannedWord.has(word) || !word) continue;
        if (wordWithOccurancesount.has(word)) {
            wordWithOccurancesount.set(word, wordWithOccurancesount.get(word) + 1);
        } else {
            wordWithOccurancesount.set(word, 1);
        }
    }
    return [...wordWithOccurancesount.entries()].sort((a, b) => b[1] - a[1])[0][0];
};
```

### 2396. Strictly Palindromic Number

```ts
function isStrictlyPalindromic(n: number): boolean {
    for(let i = 2; i<=(n - 2); i++) {
        if(n.toString(i) !== n.toString(i).split('').reverse().join('')) {
            return false;
        }
    }    
    return true;
};
```

### 3498. Reverse Degree of a String

```ts 
function reverseDegree(s: string): number {
    let sum = 0;
    for (let i = 0 ; i<s.length; i++) {
        sum += (123 - s[i].charCodeAt(0)) * (i + 1);
    }
    return sum;
};
```

### 2610. Convert an Array Into a 2D Array With Conditions

## solution 1 

```ts
function findMatrix(nums: number[]): number[][] {

    const matrixTrack = new Map();
    let matrix = [];
    for (let i = 0; i < nums.length; i++) {
        if (matrixTrack.has(nums[i])) {
            matrixTrack.set(nums[i], matrixTrack.get(nums[i]) + 1);
        } else {
            matrixTrack.set(nums[i], 0);
        }
        matrix[matrixTrack.get(nums[i])] =
            matrix[matrixTrack.get(nums[i])] ?
                [...matrix[matrixTrack.get(nums[i])], nums[i]] :
                [nums[i]];

    }
    return matrix;
};
```

## solution 2

```ts
function findMatrix(nums: number[]): number[][] {

    const matrixTrack = new Map();
    let obj = {};
    for (let i = 0; i < nums.length; i++) {
        if (matrixTrack.has(nums[i])) {
            matrixTrack.set(nums[i], matrixTrack.get(nums[i]) + 1);
        } else {
            matrixTrack.set(nums[i], 0);
        }

        if (obj[matrixTrack.get(nums[i])]) {
            obj[matrixTrack.get(nums[i])].push(nums[i]);
        } else {
            obj[matrixTrack.get(nums[i])] = [nums[i]];
        }

    }
    return Object.values(obj);
};
```

### 1561. Maximum Number of Coins You Can Get

```ts
function maxCoins(piles: number[]): number {
    let max = (piles.length) - 2; 
    let sumOfCoins = 0;
    piles.sort((a : number , b: number) => a - b);
    for(let i = 0 ; i<(piles.length /3); i++) {
        sumOfCoins += piles[max];
        max -=2;
    };
    return sumOfCoins;    
};
```

### 2785. Sort Vowels in a String

```ts
function sortVowels(s: string): string {
    const vowelCount = {
        'A': 0,
        'E': 0,
        'I': 0,
        'O': 0,
        'U': 0,
        'a': 0,
        'e': 0,
        'i': 0,
        'o': 0,
        'u': 0,
    }
    const position : number[] = [];

    for (let i = 0; i < s.length; i++) {
        if (vowelCount[s[i]] !== undefined) {
            vowelCount[s[i]] = vowelCount[s[i]] + 1;
            position.push(i);
        }
    }

    const rem = Object.entries(vowelCount).sort()
    .reduce((acc ,[val, num]) =>  acc + val.repeat(num), '');

    const letterArray = s.split('');

    for (let i = 0; i < position.length; i++) {
        letterArray[position[i]] = rem[i];
    }

    return letterArray.join('');

};
```

### 3550. Smallest Index With Digit Sum Equal to Index

```ts
function smallestIndex(nums: number[]): number {

    for(let i = 0 ; i<nums.length;i++) {
        if(i === nums[i].toString().split('').reduce((acc, cur) => Number(acc) + Number(cur) ,0)) return i;
    }

    return -1;    
};
```

### 3271. Hash Divided String

```ts
function stringHash(s: string, k: number): string {
    const charValue = lowerCharWithValue();
    let str = '';
    for(let i = 0; i< Math.ceil((s.length / k))  ; i++) {
        str += String.fromCharCode("a".charCodeAt(0) + s.slice(i * k , ((i*k) + k )).split('')
        .reduce((acc, cur) => acc + charValue[cur], 0) % 26 );

    }
    return str;
    
};

function lowerCharWithValue() : object {
    const obj = {};
    for(let i = 0 ; i<26; i++) {
        obj[String.fromCharCode("a".charCodeAt(0) + i)] = i
    }
    return obj;
}
```

### 1807. Evaluate the Bracket Pairs of a String

```ts

function evaluate(s: string, knowledge: string[][]): string {
    const knowledgeBank = Object.fromEntries(knowledge);   

    return s.replaceAll(/\(([a-zA-Z]+)\)/g, (match, key) => {
        return knowledgeBank[key] ?? "?";
    }) 
};
```

### 389. Find the Difference

```ts
function findTheDifference(s: string, t: string): string {
    let diff  = Array(26).fill(0);
    for(let i = 0; i<s.length; i++) {
        diff[ s[i].charCodeAt(0) - 97] += 1
        diff[ t[i].charCodeAt(0) - 97] -= 1
    }

    diff[t[t.length - 1].charCodeAt(0) - 97] -= 1;

    for(let i = 0 ; i<diff.length ; i++) {
        if(diff[i] !== 0) return String.fromCharCode(97+i)
    }
    return ''
};
```

### 1614. Maximum Nesting Depth of the Parentheses

```ts
function maxDepth(s: string): number {
    let stack = [];
    let depth = 0;

    for(let i = 0 ; i<s.length; i++) {
        
        if(s[i] === '(') {
            stack.push(s[i])
        } else if(s[i] === ')') {
            depth = depth <stack.length ? stack.length : depth;
            stack.pop();
        }
    }

    return depth;
};
```

### 1441. Build an Array With Stack Operations

```ts
function buildArray(target: number[], n: number): string[] {

    const stackOperation = [];
    let currentPositionofTarget = 0;

    for(let i = 1 ; i<=n ; i++) {
        if(currentPositionofTarget === target.length) return stackOperation;

        if(target[currentPositionofTarget] === i) {
            currentPositionofTarget++;
            stackOperation.push('Push');
        } else {
            stackOperation.push('Push' , "Pop");
        }
    }

    return stackOperation;    
};
```

### 387. First Unique Character in a String

```ts
function firstUniqChar(s: string): number {
    const charWithIndex = new Map();

    for(let i = 0 ;i <s.length; i++) {
        if(charWithIndex.has(s[i])) {
            charWithIndex.set(s[i] , null)
        } else {
            charWithIndex.set(s[i] , i)
        }
    }

    const firstEntry = [...charWithIndex].find(([char, index]) => index !== null);

    return firstEntry ? firstEntry[1] : -1;
    
};
```

### 2390. Removing Stars From a String

```ts
function removeStars(s: string): string {
    const char = [];

    for(let i = 0 ; i< s.length; i++) {
        if(s[i] === '*' && char.length > 0) {
            char.pop();
        } else {
            char.push(s[i])
        }
    }

    return char.join('');    
};
```

### 2221. Find Triangular Sum of an Array

```ts
function triangularSum(nums: number[]): number {

    if(nums.length === 1) return nums[0];

    let newNums = [];
    while(nums.length > 1) {
        for(let i = 0 ; i< nums.length -1 ; i++) {
            newNums.push((nums[i] + nums[i+1])%10)
        }
        nums = newNums;
        newNums = [];        
    }
    return nums[0];    
};
```

### 950. Reveal Cards In Increasing Order

## solution 1 

```ts
function deckRevealedIncreasing(deck: number[]): number[] {

    deck.sort((a: number, b: number) => a - b);
    if (deck.length < 2) return deck;
    let s = `${deck[deck.length - 1]}`;

    for (let i = 1; i < deck.length; i++) {
        if (i < 2) {
            s = `${(deck[deck.length - i - 1])},` + s
        }
        else {
            s = `${deck[deck.length - i - 1]},` + `${s.split(',').slice(-1)},` + s.split(',').slice(0, -1).join(',')
        }
    }

    return s.split(',').map((c: string) => Number(c));
};
```

## solution 2

```ts
function deckRevealedIncreasing(deck: number[]): number[] {

    deck.sort((a: number, b: number) => a - b);
    if (deck.length < 2) return deck;
    let newDeck = [deck[deck.length - 1]];

    for (let i = 1; i < deck.length; i++) {
        const last = newDeck.pop();
        newDeck.unshift(deck[deck.length - i - 1] ,last)
    }

    return newDeck;
};
```

### 219. Contains Duplicate II

```ts
function containsNearbyDuplicate(nums: number[], k: number): boolean {
    const numberWithPosition = new Map();

    for(let i = 0 ; i<nums.length; i++) {
        if(numberWithPosition.has(nums[i])) {
            
            if (i - numberWithPosition.get(nums[i]) <= k) {
                return true;
            }
        }
        
        numberWithPosition.set(nums[i] , [i]);
    }

    return false;
};
```

### 2778. Sum of Squares of Special Elements

```ts
function sumOfSquares(nums: number[]): number {
    let sum = 0;
    for(let i = 1; i<=nums.length; i++) {
        if(nums.length % i === 0) {
            sum += nums[i - 1] * nums[i - 1];
        }

    }
    return sum;
    
};
```

### 2079. Watering Plants

```ts
function wateringPlants(plants: number[], capacity: number): number {
    let step = 0;
    let water = capacity;

    for (let i = 0; i < plants.length; i++) {
        if (plants[i] > capacity) return step;


        // return to fill water 
        if (plants[i] > water) {
            water = capacity;
            step = step + i + i;
        }

        water -= plants[i];
        step++;
    }


    return step;
};
```

### 1672. Richest Customer Wealth

```ts
function maximumWealth(accounts: number[][]): number {

    let maxWealth = 0;

    for(let i = 0 ; i<accounts.length; i++) {
        let customerWealth = accounts[i].reduce((a: number , b : number) => a+b,0);
        if(maxWealth < customerWealth) maxWealth = customerWealth;
    }
    return maxWealth;
};
```

### 2124. Check if All A's Appears Before All B's

```ts
function checkString(s: string): boolean {
    let position = 0;

    for(let i = 0 ; i<s.length;i++) {
        if(s[i]=='a' && position != 0) return false;

        if(s[i] == 'b') {
            position = i + 1;
        } 

    }
    return true;
    
};
```

### 283. Move Zeroes

```ts
function moveZeroes(nums: number[]): void {
    let j = 0;

    for (let i = 0; i < nums.length; i++) {
        if (nums[i] !== 0) {
            [nums[i], nums[j]] = [nums[j], nums[i]];
            j++;
        }
    }
}
```

### 3736. Minimum Moves to Equal Array Elements III

## Solution 1
```ts
function minMoves(nums: number[]): number {
    let largestNumber = nums.sort((a : number,b : number) => a - b)[nums.length - 1];
    let moves = 0;

    for(let i = 0; i<nums.length -1; i++) {
        moves += largestNumber - nums[i];
    }

    return moves;
}
```

## Solution 2

```ts
function minMoves(nums: number[]): number {
    let sum = 0;
    let max = 0;
    for(let i = 0; i<nums.length; i++) {
        sum += nums[i];
        max = Math.max(max , nums[i])
    }
    return (max * nums.length) - sum;
};
```

### 3884. First Matching Character From Both Ends

```ts
function firstMatchingIndex(s: string): number {
    for(let i = 0 ; i<s.length; i++) {
        if(s[i] === s[s.length - i - 1]) return i;
    }
    return -1;    
};
```

### 2295. Replace Elements in an Array

```ts
function arrayChange(nums: number[], operations: number[][]): number[] {
    let numsKeys = new Map();
    
    for(let i = 0 ; i<nums.length; i++) {
        numsKeys.set(nums[i] , i);
    }

    for(let i = 0 ; i<operations.length; i++) {
        nums[numsKeys.get(operations[i][0])] = operations[i][1];
        numsKeys.set(operations[i][1],numsKeys.get(operations[i][0]))
        numsKeys.delete(operations[i][0])
    }
    
    return nums;
};
```

### 2391. Minimum Amount of Time to Collect Garbage

```ts
function garbageCollection(garbage: string[], travel: number[]): number {

    const cost = travelCost(travel);

    let metalTruckTime = 0;
    let paperTruckTime = 0;
    let garbageTruckTime = 0;

    let metalTruckPosition = 0;
    let paperTruckPosition = 0;
    let garbageTruckPosition = 0;



    for (let i = 0; i < garbage.length; i++) {
        for (let j = 0; j < garbage[i].length; j++) {
            if (garbage[i][j] === 'M') {
                metalTruckTime = metalTruckTime + 1 + ((cost[i - 1] ?? 0) - (cost[metalTruckPosition - 1] ?? 0));
                metalTruckPosition = i;
            }

            if (garbage[i][j] === 'P') {
                paperTruckTime = paperTruckTime + 1 + ((cost[i - 1] ?? 0) - (cost[paperTruckPosition - 1] ?? 0));
                paperTruckPosition = i;
            }

            if (garbage[i][j] === 'G') {
                garbageTruckTime = garbageTruckTime + 1 + ((cost[i - 1] ?? 0) - (cost[garbageTruckPosition - 1] ?? 0));
                garbageTruckPosition = i;
            }
        }
    }

    return paperTruckTime + garbageTruckTime + metalTruckTime
};

function travelCost(travel: number[]): number[] {
    const travelCost: number[] = [];

    for (let i = 0; i < travel.length; i++) {
        travelCost[i] = (travelCost[i - 1] ?? 0) + (travel[i] ?? 0)
    }

    return travelCost;
}
```

### 3894. Traffic Signal Color

```ts
function trafficSignal(timer: number): string {
    if(timer === 0) return  "Green"
    if(timer === 30) return "Orange"
    if(timer > 30 && timer <= 90) return "Red"

    return "Invalid";
};
```

### 2053. Kth Distinct String in an Array

```ts
function kthDistinct(arr: string[], k: number): string {

    const stringWithTheirCount  : Record<string, number> = {};

    for(let i = 0 ; i<arr.length  ; i++) {
        if(stringWithTheirCount[arr[i]]) stringWithTheirCount[arr[i]] = stringWithTheirCount[arr[i]]  + 1;
        else stringWithTheirCount[arr[i]]  = 1;
    }

    return (Object.entries(stringWithTheirCount)
    .filter(([str, val]: [string, number]) => val === 1)[k-1]?.[0]) ?? "";
    
};
```

### 1791. Find Center of Star Graph

```ts
function findCenter(edges: number[][]): number {
    const map = new Map();

    for(let i = 0 ; i<edges.length; i++) {
        if(map.has(edges[i][0])) map.set(edges[i][0] , (map.get(edges[i][0] )+ 1))
        else map.set(edges[i][0] , 1)

        if(map.has(edges[i][1])) map.set(edges[i][1] , (map.get(edges[i][1]) + 1))
        else map.set(edges[i][1] , 1)
    }


    return [...map].find((a) => a[1] === edges.length )[0] ?? -1;    
};
```

### 278. First Bad Version

```ts

var solution = function(isBadVersion: any) {

    return function(n: number): number {

        let left = 1;
        let right = n;

        while (left < right) {

            let mid = Math.floor(left + (right - left) / 2);

            if (isBadVersion(mid)) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }

        return left;
    };
};
```

### 1796. Second Largest Digit in a String

```ts
function secondHighest(s: string): number {
    let firstHighest: number = -Infinity;
    let secondHighest: number = -Infinity;

    for (let i = 0; i < s.length; i++) {
        const num = Number(s[i]);

        if (!Number.isNaN(num)) {
            if (num > firstHighest) {
                secondHighest = firstHighest;
                firstHighest = num;
            } 
            else if (num < firstHighest && num > secondHighest) {
                secondHighest = num;
            }
        }
    }

    return secondHighest === -Infinity ? -1 : secondHighest;
}
```