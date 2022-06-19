# TypeScript and it's use

During our first visit to an agency here in Amsterdam, we went to label A. There we received a short workshop in Typescript. In this article I'm going to write about typescript and it's use in the current industry.

## What is TypeScript?

The maintainers of TypeScript have this to say about their project.

>TypeScript is a strongly typed programming language that builds on JavaScript, giving you better tooling at any scale.
>
> *TypeScript [1]*

So TypeScript is a superset of JavaScript, the language that is being used in browsers to enhance your experience on a website. It works by writing extra syntax to catch errors and mistakes way earlier in the proces.

## How to start writing in TypeScript

Let's have a look at the basics from the TypeScript [handbook](https://www.typescriptlang.org/docs/handbook/2/basic-types.html).[2]

Let's define a variable

```javascript
const hello = "Hello world"
```

For now this is just plain JavaScript if we try to call `hello` by writing the following code

```javascript
hello()
```

Your editor isn't going to give an error so the first time you will catch the error is in the console of your browser when running the code. With TypeScript this isn't going to happen anymore because you will receive the error in your editor. Like this

```typescript
const hello = "Hello World";
 
hello();
This expression is not callable.
  Type 'String' has no call signatures.
```

So far we didn't have to write any extra code to spot the errors. But TypeScript is even more effective when you start writing types. With the explanation of the TypeScript handbook with examples during the Label A workshop.

>The primitives: `string`, `number`, and `boolean`

```typescript
  // number
  let a: number ;

  // string
  let b: string;

  // boolean
  let c: boolean;
```

>`undefined`, `null` and `any`

With undefined and null you can still acces these values when they are undefined or null. TypeScript also has a special type, any, that you can use whenever you don’t want a particular value to cause typechecking errors.

```typescript
  // undefined
  let d: undefined;

  // null
  let e: null;
```

When working with arrays, you can also define what should be in the arrays by defining the types.

```typescript
  let f: string[];

  // Object with properties 'id' and 'name' and value of type string
  let g: {id : string, name: string};

  // string OR number
  let h: string | number;

  // Array of string OR number
  let i : string [] | number [];
```

Now let's have a look at functions.

```typescript
  // Function that returns a string
  let a: () => string;

  // Function that takes a string parameter, and returns a string
  let b: (b:string) => string;

  // Function without parameters that returns nothing (void)
  let c: () => void;

  // Function that takes a person parameter (object with id: string and name: string), and returns nothing
  let d: (person :{id: string, name: string}) => void;
```

Creating object types

```typescript
export type Employee = {
  name:string,
  age: number,
  city: string,
  interests : string[]
};

export function exercise0301() {
  const employee: Employee = {
    name: 'Timothy',
    age: 25,
    city: 'Amsterdam',
    interests: ['React', 'Gatsby'],
  };
```

And by exporting the object type it is possible to reuse it whenever you need it.

```typescript
export type Company = {
  name: string,
  address: string,
  postal_code: string,
  city: string,
  employee_amount: number,
  employees: Employee []
};

export function exercise0302() {
  const company: Company = {
    name: 'Label A',
    address: 'Max Euweplein 24',
    postal_code: '1017MB',
    city: 'Amsterdam',
    employee_amount: 2,
    employees: [
      {
        name: 'Timothy',
        age: 25,
        city: 'Amsterdam',
        interests: ['React', 'Gatsby'],
      },
      {
        name: 'Marcel',
        age: 27,
        city: 'Rotterdam',
        interests: ['TypeScript', 'React Native'],
      },
    ],
  };
```

In the above code you see in the Company object type the Employee object type being re-used. These are the basics of TypeScript that I learned during the Label A workshop.

## The power of TypeScript

So the real power of TypeScript is that when you are working in larger teams it is clear to all the developers what your code should be doing. Reading about what others have to say about TypeScript it turns out that almost everyone loves it because it makes working way more efficient and the use of types makes more sense because the back-end and front-end share a sense of truth.

## Sources

[1] [TypeScript](https://www.typescriptlang.org/)
[2] [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
[Slack Testimonial](https://slack.engineering/typescript-at-slack/)
