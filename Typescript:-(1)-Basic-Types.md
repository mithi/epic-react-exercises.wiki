
## Javascript Types
- primitive types (`string`, `number`, `boolean`, `bigint`, `null`, `undefined`, `symbol`) + `object`
- loosely typed 

## Type annotations
- Typescript doesn't exist at runtime so it won't do time checking at runtime
- annotations are removed during the transpilation process
```ts
let score: number

console.log(score)
// Variable 'score' is used before being assigned.
```
```ts
let score: number
score = 10
console.log(score) // no error
```
```ts

function add(a: number, b: number): number {
  return a + b
}

const multiply = (a: number, b: number): number => a * b

function subtract(a: number, b?: number): number {
  return a - (b || 0)
}
```

## Type Inference
- can infer types most of the time
- can infer `DateConstructor` type 
```ts
let dateOfBirth = new Date(1990, 4, 7)

// type of firstName is "bob"
const firstName = "bob"
// type of full name is string
let fullName = "bob"

// type of counter is any
let counter
counter = 10

// can infer that return type of add is a number
// no need to annotate
const add = (a: number, b: number) => a + b 

// type of 10 is number
const ten = add(5, 5)

// return type is any
const addTen(a) => a + 10
// fourteen is of type any
const fourteen = addTen(4)
```

## `Any`
- if variable is of type `any`, typescript doesn't do type checking on it
- we rarely need to use it

## `Void`
- when function doesn't return anything, it's return value is of type `void`
- a variable marked as `void` can only hold `undefined` or `null`
- `void` is only really useful for function return types

## `Never`
- used to represent a type of value that will never occur
- we can use it to flag areas of code that shouldn't be reached explicitly

```ts
function outputMessage(message: string) {
  if(typeof message === "string") {
    console.log(message)
  } else {
    let invalid = message // invalid is of type message
    console.error(invalid)
  }
}
```

## `Unknown`
- Similar to `any` but this one is typesafe
```ts
function add(a: unknown, b: unknown) {
  return a + b
}
// error: Object is of type "unknown"
// errors are raised because variables of type unknown
// can't be added together
```
```ts
// this works
function add(a: unknown, b: unknown) {
  if(typeof a === "number" && typeof b === "number") {
    return a + b
  }
  return 0
}
```

### Type safe data fetching
```ts
async function getData(path: string): Promise<unknown> {
  const response = await fetch(path)
  return await response.json()
}

type Person = { id: string; name: string }

// the return type: person is Person
// is a type predicate
// a special return type that typescript compiler
// uses to know what type a particular value is
function isPerson(person: any): person is Person {
  return "id" in person && "name" in person
}

async function getPerson(): Promise<Person | null> {
  const person = await getData("/person/1")
  if(person && isPerson(person)) {
    return person
  }
  return null
}
```

## Type assertions
`getAge() as number` and `<number>getAge()` are the same
```ts

// not working as you might have expected
// but this is how typescript works as of writing
const getAge =  ()  :  any  =>  {  return  "6"  }
const age:  number  = getAge()  as  number  +  2
console.log(age) // returns "62"

```

# Tricks

Filter by either `name`, `age`, or `occupation` but NOT by `type`
```ts
interface User {
    type: 'user';
    name: string;
    age: number;
    occupation: string;
}

export function filterUsers(persons: Person[], criteria: Partial<Omit<User, 'type'>>): User[] {
    return persons.filter(isUser).filter((user) => {
        const criteriaKeys = Object.keys(criteria) as (keyof Omit<User, 'type'>)[];
        return criteriaKeys.every((fieldName) => {
            return user[fieldName] === criteria[fieldName];
        });
    });
}
```