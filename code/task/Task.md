# 📌 Таск‑задачи по JavaScript

## Оглавление

1. [Проверка знака числа](#проверка-знака-числа)  
2. [Цикл `for` 1–10](#цикл-for-1-10)  
3. [`expect`](#expect)  
4. [`createCounter` (с обычными функциями)](#createcounter-с-обычными-функциями)  
5. [`createCounter` (со стрелочными функциями)](#createcounter-со-стрелочными-функциями)  
6. [`map` без `Array.map`](#map-без-arraymap)  
7. [`filter` без `Array.filter`](#filter-без-arrayfilter)  
8. [`reduce` без `Array.reduce`](#reduce-без-arrayreduce)  
9. [`compose`](#compose)  
10. [`once`](#once)  
11. [`memoize`](#memoize)  
12. [`addTwoPromises`](#addtwopromises)  
13. [`sleep`](#sleep)  
14. [`cancellable`](#cancellable)  
15. [Простые вспомогательные функции](#простые-вспомогательные-функции)  
16. [Рюкзак: жадный и DP](#рюкзак-жадный-и-dp)  
17. [Сдача: жадный и DP](#сдача-жадный-и-dp)  
18. [Квик‑сорт](#квик-сорт)  
19. [Ханойские башни](#ханойские-башни)  

---

## Проверка знака числа

```javascript
// простой вариант проверки знака числа, число надо писать в самом коде
let number = 5;
if (number > 0) {
    console.log("Положительное число");
} else if (number < 0) {
    console.log("Отрицательное число");
} else {
    console.log("Ноль");
}

// вариант с вводом числа через консоль (prompt)
let input = prompt("Введите число");
let userNumber = Number(input);

if (isNaN(userNumber)) {
    console.log("Это не число. Пожалуйста, введите число.");
} else {
    if (userNumber > 0) {
        console.log("Положительное число");
    } else if (userNumber < 0) {
        console.log("Отрицательное число");
    } else {
        console.log("Ноль");
    }
}
```

---

## Цикл `for` 1–10

```javascript
for (let i = 1; i <= 10; i++) {
    console.log(i);
}
```

---

## `expect`

```javascript
function expect(val) {
    return {
        toBe: function(other) {
            if (val === other) {
                return true;
            } else {
                throw new Error("Not Equal");
            }
        },
        notToBe: function(other) {
            if (val !== other) {
                return true;
            } else {
                throw new Error("Equal");
            }
        }
    };
}
```

---

## `createCounter` (с обычными функциями)

```javascript
function createCounter(init) {
    let current = init;
    return {
        increment: function() {
            return ++current;
        },
        decrement: function() {
            return --current;
        },
        reset: function() {
            current = init;
            return current;
        }
    };
}
```

---

## `createCounter` (со стрелочными функциями)

```javascript
function createCounter(init) {
    let current = init;
    return {
        increment: () => ++current,
        decrement: () => --current,
        reset: () => {
            current = init;
            return current;
        }
    };
}
```

---

## `map` без `Array.map`

```javascript
function map(arr, fn) {
    let result = [];
    for (let i = 0; i < arr.length; i++) {
        result.push(fn(arr[i], i));
    }
    return result;
}
```

---

## `filter` без `Array.filter`

```javascript
function filter(arr, fn) {
    let result = [];
    for (let i = 0; i < arr.length; i++) {
        if (fn(arr[i], i)) {
            result.push(arr[i]);
        }
    }
    return result;
}
```

---

## `reduce` без `Array.reduce`

```javascript
function reduce(nums, fn, init) {
    let result = init;
    for (let i = 0; i < nums.length; i++) {
        result = fn(result, nums[i]);
    }
    return result;
}
```

---

## `compose`

```javascript
function compose(functions) {
    return function(x) {
        let result = x;
        for (let i = functions.length - 1; i >= 0; i--) {
            result = functions[i](result);
        }
        return result;
    };
}
```

---

## `once`

```javascript
function once(fn) {
    let called = false;
    let result;

    return function(...args) {
        if (!called) {
            called = true;
            result = fn.apply(this, args);
            return result;
        }
        return undefined;
    };
}
```

---

## `memoize`

```javascript
function memoize(fn) {
    const cache = new Map();

    return function(...args) {
        const key = JSON.stringify(args);

        if (cache.has(key)) {
            return cache.get(key);
        }

        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}
```

---

## `addTwoPromises`

```javascript
async function addTwoPromises(promise1, promise2) {
    return (await promise1) + (await promise2);
}
```

---

## `sleep`

```javascript
async function sleep(millis) {
    return new Promise(resolve => setTimeout(resolve, millis));
}
```

---

## `cancellable`

```javascript
function cancellable(fn, args, t) {
    let timeoutId, cancelled = false;
    const startTime = Date.now();

    const cancelFn = () => {
        if (!cancelled) {
            cancelled = true;
            clearTimeout(timeoutId);
        }
    };

    timeoutId = setTimeout(() => {
        if (!cancelled) {
            const result = fn(...args);
            console.log([{ "время": Date.now() - startTime, "возвращено": result }]);
        }
    }, t);

    return cancelFn;
}
```

---

## Простые вспомогательные функции

```javascript
// Сложение
function t(a, b) {
    return a + b;
}
console.log(t(5, 7));

// Вывод массива
function printArray(arr) {
    for (let i = 0; i < arr.length; i++) {
        console.log(arr[i]);
    }
}
let myArray1 =;[11][12][13][14][15][16][17][18]
printArray(myArray1);

// Сумма элементов массива через цикл
function sumArrayLoop(arr) {
    let sum = 0;
    for (let i = 0; i < arr.length; i++) {
        sum += arr[i];
    }
    return sum;
}
sumArrayLoop();[12][13][14][15][11]
```

---

## Рюкзак: жадный и DP

```javascript
// Жадный алгоритм рюкзака
function getGreedyKnapsack(capacity, items) {
    items.sort((a, b) => (b.price / b.weight) - (a.price / b.weight));

    let totalWeight = 0;
    let totalValue = 0;

    for (let item of items) {
        if (totalWeight + item.weight <= capacity) {
            totalWeight += item.weight;
            totalValue += item.price;
        }
    }

    return totalValue;
}

// Пример
const capacity = 10;
const items = [
    { name: "Корица", weight: 4, price: 10000 },
    { name: "Шафран", weight: 2, price: 5000 },
    { name: "Ваниль", weight: 3, price: 4000 },
    { name: "Мускат", weight: 1, price: 2000 }
];
const result = getGreedyKnapsack(capacity, items);
console.log("Максимальная стоимость рюкзака:", result);


// Рюкзак с помощью динамического программирования
function getKnapsackDP(capacity, items) {
    const n = items.length;
    const dp = Array.from({ length: n + 1 }, () => Array(capacity + 1).fill(0));

    for (let i = 1; i <= n; i++) {
        for (let w = 0; w <= capacity; w++) {
            if (items[i - 1].weight <= w) {
                dp[i][w] = Math.max(
                    dp[i - 1][w],
                    dp[i - 1][w - items[i - 1].weight] + items[i - 1].price
                );
            } else {
                dp[i][w] = dp[i - 1][w];
            }
        }
    }

    let w = capacity;
    const bag = [];
    for (let i = n; i > 0; i--) {
        if (dp[i][w] !== dp[i - 1][w]) {
            bag.push(items[i - 1]);
            w -= items[i - 1].weight;
        }
    }

    const totalWeight = bag.reduce((sum, item) => sum + item.weight, 0);
    const totalValue = dp[n][capacity];

    return { bag: bag.reverse(), totalWeight, totalValue };
}

const dpResult = getKnapsackDP(9, items);
console.log("Рюкзак (DP):", dpResult.bag);
console.log("Общий вес:", dpResult.totalWeight, "Общая стоимость:", dpResult.totalValue);
```

---

## Сдача: жадный и DP

```javascript
// Сдача — жадный алгоритм
const coins =.sort((a, b) => b - a);[14][15][19][20][12]
let a = 25; // сдача
const resultCoins = [];

for (let i = 0; i < coins.length; i++) {
    let b = coins[i];
    while (a - b >= 0) {
        resultCoins.push(b);
        a -= b;
        if (a === 0) break;
    }
    if (a === 0) break;
}

if (a === 0) {
    console.log("Монеты для сдачи:", resultCoins);
} else {
    console.log("Невозможно выдать сдачу точно!");
}


// Сдача — динамическое программирование
function getChangeDP(amount, coins) {
    const dp = Array(amount + 1).fill(Infinity);
    const prev = Array(amount + 1).fill(-1);
    dp = 0;

    for (let i = 1; i <= amount; i++) {
        for (let coin of coins) {
            if (i - coin >= 0 && dp[i - coin] + 1 < dp[i]) {
                dp[i] = dp[i - coin] + 1;
                prev[i] = coin;
            }
        }
    }

    if (dp[amount] === Infinity) {
        return "Невозможно выдать сдачу точно!";
    }

    const result = [];
    let curr = amount;
    while (curr > 0) {
        result.push(prev[curr]);
        curr -= prev[curr];
    }

    return result;
}

const coinsDP =;[15][19][20][12][14]
const amount = 25;
const change = getChangeDP(amount, coinsDP);
console.log("Монеты для сдачи (DP):", change);
```

---

## Квик‑сорт

```javascript
// Вариант 1: через sort + split
function sortAndSplit(arr) {
    const sorted = arr.sort((a, b) => a - b);
    const lessThanFive = sorted.filter(num => num < 5);
    const fiveOrMore = sorted.filter(num => num >= 5);
    return { lessThanFive, fiveOrMore };
}

const array1 =;[13][17][19][20][21][22][11][12][14][15]
const result1 = sortAndSplit(array1);
console.log("Меньше 5:", result1.lessThanFive);
console.log("5 и больше:", result1.fiveOrMore);


// Вариант 2: классический quickSort
function quickSort(arr) {
    if (arr.length <= 1) return arr;

    const pivot = arr[Math.floor(arr.length / 2)];
    const left = arr.filter(el => el < pivot);
    const middle = arr.filter(el => el === pivot);
    const right = arr.filter(el => el > pivot);

    return [...quickSort(left), ...middle, ...quickSort(right)];
}

const array2 =;[17][19][20][21][22][11][12][13][14][15]
const sortedArray = quickSort(array2);
console.log("Отсортированный массив:", sortedArray);
```

---

## Ханойские башни

```javascript
// Алгоритм Ханойских башен (без DOM, только логика)

// Функция, которая возвращает массив ходов [[from, to], ...]
function hanoi(n, from, to, aux) {
    if (n === 0) return [];
    return [
        ...hanoi(n - 1, from, aux, to),
        [from, to],
        ...hanoi(n - 1, aux, to, from)
    ];
}

const n = 3; // количество дисков
const moves = hanoi(n, 0, 2, 1); // 0 – левый стержень, 1 – средний, 2 – правый

console.log("Ходы Ханойских башен:");
moves.forEach(([from, to], i) => {
    console.log(`${i + 1}. Переместить с ${from} на ${to}`);
});

// Вариант с визуализацией в браузере — HTML + JS — можно оставить отдельно.
// В этом MD‑файле оставим только логику.
```
