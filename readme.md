# Parameter Verification with JavaScript Proxy

## Introduction

JavaScript's `Proxy` object allows you to intercept and customize operations performed on objects and functions. One powerful use case is to verify function parameters at runtime, ensuring that arguments match expected types before the function executes.

## How It Works

By wrapping a function with a Proxy and using the `apply` trap, you can intercept function calls and check the types of arguments. If any argument does not match the expected type, you can throw an error, preventing the function from running with invalid parameters.

## Example Implementation

```js
function Add(num1, num2) {
    return num1 + num2;
}

function ParameterVerifyFunction(func, ...types) {
    return new Proxy(func, {
        apply(target, thisArg, argumentsList) {
            types.forEach((type, index) => {
                if (typeof argumentsList[index] !== type) {
                    throw new TypeError(`Argument at position ${index} is not of type ${type}, received ${typeof argumentsList[index]}, value: ${argumentsList[index]}`);
                }
            });
            return Reflect.apply(target, thisArg, argumentsList);
        }
    });
}

const VerifiedAdd = ParameterVerifyFunction(Add, 'number', 'number');
console.log(VerifiedAdd(5, 10)); // 15
console.log(VerifiedAdd(5, '10')); // Throws TypeError
```

## Usage Steps

1. Define your function (e.g., `Add`).
2. Wrap it with `ParameterVerifyFunction`, specifying the expected types as strings (e.g., `'number'`).
3. Call the wrapped function. If an argument does not match the expected type, a `TypeError` is thrown.

## Benefits
- Ensures type safety at runtime.
- Prevents bugs caused by invalid arguments.
- Easy to extend for more complex validation.

## Reference
- [MDN Web Docs: Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
