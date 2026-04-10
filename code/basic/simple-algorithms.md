# 📚 Простые алгоритмы и функции JavaScript  

---

## Оглавление

1. [Проверка знака числа](#проверка-знака-числа)  
2. [Цикл `for` 1–10](#цикл-for-1-10)  
3. [`createHelloWorld`](#createhelloworld)  
4. [`createCounterRegular`](#createcounterregular)  
5. [`createCounterArrow`](#createcounterarrow)  
6. [`expect`](#expect)  
7. [`argumentsLength`](#argumentslength)  
8. [`map` без `Array.map`](#map-без-arraymap)  
9. [`filter` без `Array.filter`](#filter-без-arrayfilter)  
10. [`reduce` без `Array.reduce`](#reduce-без-arrayreduce)  
11. [`compose`](#compose)  
12. [`once`](#once)  
13. [`memoize`](#memoize)  
14. [`addTwoPromises`](#addtwopromises)  
15. [`sleep`](#sleep)  
16. [`cancellableTimeout`](#cancellabletimeout)  
17. [`cancellableInterval`](#cancellableinterval)  
18. [Простые вспомогательные функции](#простые-вспомогательные-функции)  
19. [Промисы: синхронный и асинхронный код](#промисы-синхронный-и-асинхронный-код)  
20. [Observable и Subscription на чистом JS](#observable-и-subscription-на-чистом-js)  
21. [Observable и Subscription через RxJS](#observable-и-subscription-через-rxjs)  

---

## Проверка знака числа

```javascript
let number = 5;
if (number > 0) {
    console.log("Положительное число");
} else if (number < 0) {
    console.log("Отрицательное число");
} else {
    console.log("Ноль");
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

## `createHelloWorld`

```javascript
function createHelloWorld() {
    return function() {
        return "Hello world";
    };
}
```

---

## `createCounterRegular`

```javascript
function createCounterRegular(init) {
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

## `createCounterArrow`

```javascript
function createCounterArrow(init) {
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

## `expect`

```javascript
function expect(val) {
    return {
        toBe: function(other) {
            if (val === other) return true;
            throw new Error("Not Equal");
        },
        notToBe: function(other) {
            if (val !== other) return true;
            throw new Error("Equal");
        }
    };
}
```

---

## `argumentsLength`

```javascript
function argumentsLength(...args) {
    return args.length;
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

## `cancellableTimeout`

```javascript
function cancellableTimeout(fn, args, t) {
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

## `cancellableInterval`

```javascript
function cancellableInterval(fn, args, t) {
    const results = [];
    const startTime = Date.now();

    function callFn() {
        const currentTime = Date.now();
        results.push({
            время: currentTime - startTime,
            возвращено: fn(...args)
        });
    }

    callFn();
    const intervalId = setInterval(callFn, t);

    const cancelFn = () => clearInterval(intervalId);
    cancelFn.results = results;

    return cancelFn;
}
```

---

## Простые вспомогательные функции

### Функция сложения

```javascript
function t(a, b) {
    return a + b;
}
```

### Вывод массива по элементам

```javascript
function printArray(arr) {
    for (let i = 0; i < arr.length; i++) {
        console.log(arr[i]);
    }
}
```

### Числа Фибоначчи (оптимизированная версия без рекурсии)

```javascript
function fibonacci(n) {
    if (n <= 1) return n;
    let a = 0, b = 1;
    let temp;
    for (let i = 2; i <= n; i++) {
        temp = b;
        b = a + b;
        a = temp;
    }
    return b;
}
```

### Сумма элементов массива через цикл

```javascript
function sumArrayLoop(arr) {
    let sum = 0;
    for (let i = 0; i < arr.length; i++) {
        sum += arr[i];
    }
    return sum;
}
```

---

## Промисы: синхронный и асинхронный код

JavaScript использует `Promise` для работы с асинхронным кодом, но важно понимать, что **сам `new Promise` выполняется синхронно**, а `resolve` может быть вызван и сразу, и через таймер.

### ✅ Пример 1 — синхронный промис (выполняется сразу)

```javascript
// ✅ ПЕРВЫЙ - выполняется сразу
const promise1 = new Promise(resolve => resolve('Готово!'));
promise1.then(result => console.log(result)); // Выведет: "Готово!" СРАЗУ
```

### ✅ Пример 2 — асинхронный промис (через таймер)

```javascript
// ✅ ВТОРОЙ - ждёт 1 секунду  
const promise2 = new Promise(resolve => {
    setTimeout(() => resolve('Готово через секунду!'), 1000);
});
promise2.then(result => console.log(result)); // Выведет через 1 СЕКУНДУ
```

---

## Observable и Subscription на чистом JS

```javascript
class SimpleObservable {
    constructor(subscriber) {
        this.subscriber = subscriber;
    }

    subscribe(observer) {
        // Создаем subscription объект
        const subscription = {
            closed: false,
            unsubscribe: () => {
                subscription.closed = true;
                console.log('🛑 Подписка отменена!');
            }
        };

        // Запускаем Observable только при подписке
        const handle = this.subscriber({
            next: (value) => {
                if (!subscription.closed) {
                    observer.next?.(value);
                }
            },
            error: observer.error,
            complete: () => {
                if (!subscription.closed) {
                    observer.complete?.();
                    subscription.closed = true;
                }
            }
        }, subscription);

        // Возвращаем cleanup функцию если Observable ее предоставил
        if (handle) {
            subscription.unsubscribe = () => {
                handle();
                subscription.closed = true;
                console.log('🛑 Подписка отменена!');
            };
        }

        return subscription;
    }
}
```

### Пример 1: обычный Observable

```javascript
console.log('🔥 ДЕМО Observable + Subscription\\n');

const counterObservable = new SimpleObservable((observer, subscription) => {
    let count = 1;
    console.log('📡 Observable запущен');

    const intervalId = setInterval(() => {
        if (subscription.closed) {
            clearInterval(intervalId);
            return;
        }

        observer.next(`Значение #${count++}`);

        if (count > 5) {
            clearInterval(intervalId);
            observer.complete();
        }
    }, 1000);

    // Возвращаем функцию очистки
    return () => clearInterval(intervalId);
});

// Подписываемся
const subscription1 = counterObservable.subscribe({
    next: (value) => console.log('✅ Получено:', value),
    complete: () => console.log('🎉 Observable завершен автоматически!')
});

console.log('📋 Subscription1 создана:', subscription1);
```

### Пример 2: ручная отписка

```javascript
console.log('\\n🔄 Запускаем второй Observable с отпиской через 3 сек...\\n');

const manualObservable = new SimpleObservable((observer, subscription) => {
    let i = 1;
    console.log('📡 Manual Observable запущен');

    const id = setInterval(() => {
        observer.next(`Manual #${i++}`);
    }, 500);

    return () => {
        clearInterval(id);
        console.log('🧹 Manual Observable очищен');
    };
});

const subscription2 = manualObservable.subscribe({
    next: value => console.log('🔄', value)
});

// Отписываемся через 3 секунды
setTimeout(() => {
    console.log('\\n🛑 Ручная отписка!');
    subscription2.unsubscribe();
}, 3000);
```

---

## Observable и Subscription через RxJS

### Установка RxJS (Node.js)

```bash
npm install rxjs
```

### Импорт и создание Observable

```javascript
// Для Node.js
const { Observable } = require('rxjs');

// Создаём Observable вручную
const manualRxObservable = Observable.create((observer) => {
    console.log('📡 Rx Observable запущен');

    let i = 1;
    const id = setInterval(() => {
        observer.next(`Rx #${i++}`);
    }, 500);

    // Очистка при отписке
    return () => {
        clearInterval(id);
        console.log('🧹 Rx Observable очищен');
    };
});
```

### Подписка и отписка через RxJS‑Subscription

```javascript
let subscription$;

console.log('\\n🔄 Запускаем Rx Observable с отпиской через 3 сек...\\n');

subscription$ = manualRxObservable.subscribe({
    next: (value) => console.log('🔄 [Rx]', value),
    error: (err) => console.error('❌ [Rx] Ошибка:', err),
    complete: () => console.log('🎉 [Rx] Observable завершён')
});

// Отписка через 3 секунды
setTimeout(() => {
    console.log('\\n🛑 Ручная отписка через RxJS Subscription!');
    if (subscription$) {
        subscription$.unsubscribe();
    }
}, 3000);
```