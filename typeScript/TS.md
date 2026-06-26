# 入门内容

\*\*官网地址：\*\*<https://www.typescriptlang.org/zh/>

\*\*演练场： \*\*  [笔记地址](https://www.typescriptlang.org/zh/play?target=7#code/PTAEBUGVUejNDR-Qi9GDfTQXPqG8fQ0eqBC3QmumEADQW+jAAKICgRRB5W0AnIwCzVAYlQDsB7AEwFMArAZ0Dc9QWDlAvwGAXt0ClxoDHowNRKUQMdygQA9AMP+AAdMCBkYkAIRtzlkwiJIHhDQM4qgAXdA33KBVeUyBMVMD30YF+EwFjygCnVdgReVADc7zAMAF8YjuYAX4wBkIpBJtUHxMQCx-zF84QEzFOSwkQEwFQHBjQCztLC8+QHmFbkcgpOTAOw90sPQMSMAXs0ACpUBSOUAeCyxMQAGLQFPzUPIAKUhmjFBIABcAJwBLBgBzUAA5AFcAWwAjNmHQACEmJgAbNgBDBlAAVQZ2ADNxthYZ2a2tgYBPJe310YmASQZB0AB5RY42ADGgzCmEA4BaAC5tQOC9IA0zMA6tqAWetAPA6cRIOy+ADcAIwALgYC2WqwAvKAsQBuNFsTEAJhxXBG4ymJIARAALNi3JjMino0AYgDMOMWmx2+1AJJGszYPKpfIALHSGZMKRi5eLQMyAO5MYZbFjcsL4250WYnNjnBiXQD6cjBAABygFnPTAAGkAV8rKQCQ5oAwuTB4Pk7sAKHIu922wBUcoAeBUpXyNWwAarthnibncSdGZV9TWcLiw4wmM+as+q8xbLhSQRhABXGgFrTSN8gCs6qxAAY03yAGzq5m7LsG3kYgDs6sl0s6YEAQZqAHPNABvxgBg9QDY5oBng24tsA7BbyQDSsWGTHpMPJAPfKgFO5QD+8oAKV329whNYxAA4cWeG9T+Sqrx32ZyDdfB8MpU-1amR6AJ0AbfjAkwKt5FEQBNv0ADeVAHnEjdo0ANCNAFAAoss3kQANvMAEuiYjPMJAE34wA3RUAPO0bSgLBQ1AysnT4QBT90AZQTAGV9QBZJWUDc+nkeRAAEjfcq1w3sAE5fyTFtsUbQszWLFhS17LEsXVSBHmFLYAApO2ZABKClyCgZwECKA8MlUPTNAUQBP7UAFL1ECwEz5EARh17EAVH1jws6yuEwMI1leD5BhgABRSBqUbQKsEABtMCEAVZtLyxal735BhS3IQADtUALjkASYBh6UAB41ADgzLBYMEKpAE5TLj9ywvpbJgQAOPRguFACN0mD3LSjLMSxflYq0sA6oajA7JdAQYAyLAI3IJr6T5LEFWitqSTlWsKVGlraxxNkOS2LkX1WrlS1G7Y2AAOjWiZlOxWtNKAA)

**重要概念：** TypeScript（TS）是一种编译时的静态类型语言，是一种强类型语言

1.  **静态类型**: 在TypeScript中，变量和函数的类型是在编写代码时指定的，而不是在运行时确定的。这有助于捕捉类型错误，并提供更好的代码自动补全、导航和重构支持。
2.  **编译时**: 浏览器和nodejs并不能直接识别TS代码，需要编译成js代码。TypeScript在**编译到JavaScript之前**进行类型检查。这意味着任何类型错误都会在编译时被发现，而不是在代码运行时。
3.  **强类型语言**: 这个术语通常用来描述那些在编译时执行严格的类型检查的语言。

## 安装与运行

### 安装

建议全局安装

```js
npm i -g typescript
```

安装好之后，就可以直接使用tsc来编译ts文件了

### 编译

我们现在可以创建一个ts文件，并将他编译成js文件，比如下面简单的代码

```js
let str:string = "hello";
```

但是，就是这么简单的代码，**编译之后却会报错。**

不用担心，这个错误，并不是我们的错误，原因是默认情况下，TS会做出下面的几种假设：

1、假设当前环境在DOM环境中
2、如果代码中没有模块化语句，默认代码是全局执行的，所以变量就是全局变量
要最简单的解决，就是用模块化

可以加上TS的**配置文件**，或者`tsc`命令行的选项参数

### tsconfig.json配置文件

官方配置文件说明地址：[tsconfig.json](https://www.typescriptlang.org/tsconfig)

具体说明见**tsconfig.json.xmind**
![[tsconfig.json.xmind]]

如果项目中指定了`tsconfig.json`文件，运行`tsc`不需要再指定文件路径地址

```json
{
  "compilerOptions": {
    "target": "ES2017", // 编译目标版本
    "lib":["ES2017","DOM","DOM.Iterable"], // 需要引用的库
    "outDir": "./dist" // 指定输出目录，如果未指定和对应的.ts文件同目录
  },
  "include": ["src/**/*.ts"] // 指定需要编译的文件或目录
}
```

### 使用第三库简化流程

**ts-node:** 将ts代码在内存中完成编译，同时完成运行

**安装:**

    npm i -g ts-node

**运行:**

    ts-node src/index.ts

**nodemon:** 检测文件变化

**安装:**

    npm i -g nodemon

**运行:**

    nodemon --exec ts-node src/index.ts

当然，我们可以像之前一样，将这个代码放入到`package.json`的 scripts 属性中

    "scripts": {
        "start": "nodemon --exec ts-node src/index.ts"
    },

## 开发相关设置

### tsconfig初始化

```shell
tsc --init
```

### 工程切换Typescript

如果本地工程中也安装了typescript，并且希望相关类型引用指向本地typescript，而不是vscode内置的typescript，可以自行进行切换

`Ctrl` (`Command` 在 macOS) + `Shift` + `P`  打开**命令面板**，输入`Select Typescript Version`，选择切换即可

![image-20240130104125285](./assets/image-20240130104125285.png)

![image-20240130104200503](./assets/image-20240130104200503.png)

### 开发相关设置

在\*\*「设置」**中，**「打开工作区设置」\*\*，由于内容较多，可以使用搜索词：**typescript inlay hints**

对于新手，推荐开启的配置项主要是这几个：

*   Function Like Return Types，显示推导得到的函数返回值类型；
*   Parameter Names，显示函数入参的名称；
*   Parameter Types，显示函数入参的类型；
*   Variable Types，显示变量的类型。

![image-20231202113706146](./assets/image-20231202113706146.png)

```javascript
{
  "typescript.inlayHints.functionLikeReturnTypes.enabled": true,
  "typescript.inlayHints.parameterNames.enabled": "all",
  "typescript.inlayHints.parameterTypes.enabled": true,
  "typescript.inlayHints.variableTypes.enabled": true
}

```

![image-20231202114650921](./assets/image-20231202114650921.png)

> 当然，并不是所有人都习惯这样的显示方式，你可以根据自己的需要进行调整。

### VS Code插件

\*\*Error Lens：\*\*这个插件能够把错误直接显示到代码文件中的对应位置：

![image-20231202115407521](./assets/image-20231202115407521.png)

## TS常见类型

### JS数据类型

*   number
*   string
*   boolean
*   null
*   undefined
*   symbol
*   bigint
*   object

### any

any类型可以绕过类型检查，因此，any类型的数据可以赋值给任意类型,当然如果没有约束，也没有类型推断

### 字面量类型

```js
const b = "hello";
const c = null;

let d: "hello";
d = "hello"; 
// d = "world"; // 报错,只能赋值为hello
```

### 联合类型

```typescript
let v1: string | number | undefined = undefined;
v1 = "hello";
v1 = 123;

let v2: "男" | "女";
v2 = "女"

let v3: "UP" | "DOWN" | "LEFT" | "RIGHT";
v3 = "RIGHT";
```

### 数组

数组可以通过\*\*类型\[]\*\*来表示，比如 `number[]`、`string[]`、`boolean[]`等

数组也可以通过`Array<elemType>`来表示，比如`Array<number>`、`Array<string>`、`Array<boolean>`等

```typescript
const arr1 = [1, 2, 3, 4, 5];
const arr2: string[] = ["a", "b", "c", "d", "e"];
const arr3: number[] = [1, 2, 3, 4, 5];
const arr4: Array<number> = [1, 2, 3, 4, 5];
```

空数组默认推断为`any[]`,不过这个和**相关类型检查机制有关联**

```typescript
const arr5 = [];
arr5.push(123);
arr5.push("123");
```

数组也能联合类型

```typescript
let arr6: (string | number)[] = [1, "2", 3, "4"];
let arr7: Array<string | number> = [1, "2", "3", 4];
// 注意和下面写法的区别
let arr8: string[] | number[] = [1, 2, 3, 4];
let arr9: Array<string> | Array<number> = ["1", "2", "3", "4"];
```

### 元祖类型(Tuple)

一个固定长度的数组，并且数组中每一项的类型确定

```typescript
const tuple1: [number, number] = [1, 2];
const tuple2: [number, string] = [1, "2"];
```

**场景:** 在地图中,使用经纬度坐标来标记位置信息

可以使用数组来记录坐标,那么,该数组中只有两个元素,并且这两个元素都是数值类型

```js
let position: number[] = [39.5427, 116.2317]
```

使用 **number\[]** 的缺点: 不严谨,因为该类型的数组中可以出现任意多个数字

**更好的方式:** 元组(Tuple)

元组类型时另一种类型的数组,他确切的知道包含多少个元素,以及特定索引对应的类型

```js
let position: [number, number] = [39.5427, 116.2317]
```

**解释:**

元组类型可以确切的标记处有多少个元素,以及每个元素的类型。示例中,元素有两个元素,每个元素的类型都是number

**容易混淆的赋值**

```typescript
let tuple3: [] = []; // 空元祖

// tuple3 = [1];//报错

let value = [] // 这样才表示暂时的空数组，不过类型是any[]
```

### 函数

和js的区别无非也就是多了参数和返回值类型的类型定义

返回值类型可以进行推断，其实参数的类型也能够通过类型检查的`"noImplicitAny": false,`配置设定取消

```typescript
function add(a: number, b: number):number {
  return a + b;
}

const r = add(1, 2);
```

**可选参数与默认参数**

```typescript
function sum1(a: number, b: number, c?: number) { 
  console.log(a, b, c);
}
sum1(3, 4);

// 默认参数本身就是可选参数
function sum2(a: number, b: number, c = 10) { 
  console.log(a, b, c);
}
```

**剩余参数**

```typescript
const fn = (a: number, b: number, ...args:number[]) => { 
  console.log(a, b, args[0]);
}
```

### void

函数没有显式的返回值类型，会被默认的推导为`void`

```typescript
function print():void{
  console.log("1.登录");
  console.log("2.注册");
}
```

### 泛型

TypeScript中的泛型是一种工具，它允许在定义函数、接口或类时提供一个类型变量。这种类型变量可以被视为一种特殊的标记，它允许你在不同的地方使用不同的、具体的类型。泛型提供了一种方式来创建可重用的组件，这些组件可以支持多种类型的数据，同时保持类型的安全性。

```typescript
function identity<T>(arg: T): T {
  return arg;
}

let output1 = identity<string>("myString");  // 明确指定T为string
// 也可以使用类型推断
let output2 = identity("myString");  // 类型推断，T被推断为string
let output3 = identity(123);  // 类型推断，T被推断为number
console.log(output1, output2, output3);

function getTuple<T>(a: T, b: T){ 
  return [a, b]
}
const as = getTuple<string>("hello", "world");

function myNumberFilter(arr:number[],callback:(item:number, index?:number) => boolean):number[] { 
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i];
    if (callback(item)) {
      result.push(item);
    }
  }
  return result;
}
const filterArr1 = myNumberFilter([1, 2, 3, 4, 5], item => item % 2 === 0);
console.log(filterArr1);

function myFilter<T>(arr:T[], callback:(item: T,index?:number) => boolean):T[] { 
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i];
    if (callback(item)) {
      result.push(item);
    }
  }
  return result;
}

const filterArr2 = myFilter(["xxx.js","aaa.java","bbb.md"], item => item.endsWith(".js"));
console.log(filterArr2);
```

### 对象字面量类型

```typescript
const obj1 = {
  name: "lily",
  age: 18,
};

// 其实是下面的简写：
const obj2: {
  name: string;
  age: number;
} = {
  name: "lily",
  age: 18,
};

// 同样，在函数中也可以使用对象字面量
function getInfo(user: { name: string; age: number }):{ name: string; age: number }[] {
  // todos...
  return [
    {
      name: "lily",
      age: 18,
    },
    {
      name: "lucy",
      age: 20,
    }
  ]
}
```

### 自定义类型:类型别名与接口

在TS中，\*\*类型别名（Type Aliases）**和**接口（Interfaces）\*\*是两种定义对象类型的方式。它们在很多情况下可以互换使用，但各自有其特点和最佳应用场景。

**类型别名**是一种为类型创建新名称的方式，就是取一个新的名字。类型别名可以是任何有效的类型，包括基本类型、联合类型、元组等

```typescript
type TypeName = /* some type */

type Point = {
  x: number;
  y: number;
};

type ID = string | number;

type Age = number;

type User = {
  name: string;
  age: Age;
};

const obj3: User = {
  name: "lily",
  age: 18,
}

```

**接口**是面向对象的概念，因此它定义对象结构的一种方式，它描述了对象的形状，即对象应该有哪些属性以及属性的类型。接口主要用于声明对象的结构

```typescript
interface InterfaceName {
  // structure
}

interface Person {
  id: number
  name: string
  age: number
}

const obj4: Person = {
  id: 1,
  name: "lily",
  age: 18,
}
```

有了自定义的类型之后，可以很方便的在函数和数组中使用

```typescript
function fn1(user: User) { 
  console.log(user.name);
}

const users: User[] = [
  {
    name: "lily",
    age: 18,
  },
  {
    name: "lucy",
    age: 20,
  },
];
```

**类型中的函数声明与可选属性**

```typescript
type InfoFn = (id: number, name?: string) => string;

interface Book{
  id: number
  name: string
  price?: number
  show(id: number): void
  filter: (id: number) => void 
  info: InfoFn
  author:User
}

const book: Book = {
  id: 1,
  name: "javascript",
  show(id: number) {
    console.log(id);
  },
  filter(id: number) {
    console.log(id);
  },
  info(id: number, name?: string) {
    return "hello";
  },
  author: {
    name: "lily",
    age: 18,
  }
}
```

### 交叉类型

```typescript
type A = {
  id: number
  name: string
}
type B = {
  age: number
}
type C = A & B;
type D = A | B;

// 注意类型C与类型D的区别
/*
const v5: C = {
  id: 1,
  name: "lily",
  // age: 18, //error 缺少age属性
}
*/

const v6: D = {
  id: 1,
  name: "lily",
  // age: 18,
}
```

### 类型断言

类型断言是一种告诉编译器“我知道我在做什么”的方式。允许你将一个变量指定为更具体或更宽松的类型。

简单来说，TS根据它的类型推测，并不能确定到底是什么类型。但是我们明确知道一个值的类型，那我们就人为的干涉一下。告诉TS，这就是某种类型，别怕

**语法:**

```typescript
<类型>值 
或者 
值 as 类型
```

```typescript
let someValue: any = "this is a string";
let strLength1: number = (<string>someValue).length;
// 如果要写断言，建议用as，因为上面的形式在react中会有歧义。尖括号语法与JSX的标签语法相冲突
let strLength2: number = (someValue as string).length;
```

**非空断言**

当你确信某个值不是`null`或`undefined`时，可以使用非空断言

**语法:** `值!`，比如`someValue!`

```typescript
let maybeString: string | null = "hello";
let definitelyString = maybeString!;
```

```typescript
function getRandom(length?: number) { 
  if (!length) {
    return undefined;
  }
  
  return Math.random().toString(36).slice(-length);
}
let s = getRandom(6);
// 可以使用类型断言
(s as string).charAt(0);
// 由于就是字符串和非空的处理，可以使用非空断言
s!.charAt(0);
```

```typescript
type Box = {
  id: number
  name: string
}

function getBox(): Box | undefined {
  if (Math.random() > 0.5) {
    return {
      id: 1,
      name: "box1",
    }
  }
  return undefined;
}

function createProduction(box:Box) { 
  // todos...
}

createProduction(getBox() as Box);
// 非空断言
createProduction(getBox()!);
```

比如常见的dom操作

```typescript
const inputDom = document.querySelector("input");
inputDom!.addEventListener("change", e => { 
  console.log((e.target as HTMLInputElement).value);
})
```

> 所有的DOM相关的类型声明都在核心库定义文件`lib.dom.d.ts`中，要查找相关的Element，可以查看i**nterface HTMLElementTagNameMap**

### 可选链操作符

注意，可选链操作符是ES2020新的语法特性，并不是TS的新特性

可选链操作符 `?.` 使得我们在尝试访问一个对象的属性或调用一个方法时，如果该对象是 `undefined` 或 `null`，不会引发错误，而是会返回 `undefined`。这样可以避免使用冗长的条件语句来检查对象的每个层级。

```typescript
interface Address {
  street?: string;
  city?: string;
}

interface Student {
  name: string;
  address?: Address;
}

let student: Student = {
  name: "Rose",
  address: {
    city: "上海"
    // 注意：这里没有提供street属性
  }
};

// 使用可选链安全地访问street属性
let street = student.address?.street; // street将为undefined，但不会抛出错误

console.log(street); // 输出 undefined
```

## 类型声明

### 什么是类型声明文件

在前面的代码中，我们说从 `typescript` 编译到 `Javascript` 的过程中，类型消失了，比如下面的代码：

```typescript
const str = "hello";
type User = {
    id: number
    name: string
    show?: (id: number, name: string) => void
}

const u:User = {
    id:1,
    name:"张三",
    show(id,name){
        console.log(id,name)
    }
}

const users:Array<User> = [
    {id:1,name:"jack"},
    {id:2,name:"rose"}
]

function addUser(u:User){
    // todos...
    return true;
}

addUser(u);
```

**编译成javascript之后：**

```javascript
"use strict";
const str = "hello";
const u = {
    id: 1,
    name: "张三",
    show(id, name) {
        console.log(id, name);
    }
};
const users = [
    { id: 1, name: "jack" },
    { id: 2, name: "rose" }
];
function addUser(u) {
    // todos...
    return true;
}
addUser(u);
```

但是是真的消失了吗？其实并不是，如果大家留意之前我们在[Playground](https://www.typescriptlang.org/zh/play?#code/MYewdgzgLgBNBOMC8MBEALApgG2yVA3AFBQCeADpjAKoSaIoDeRMrMAlgCYBcMYArgFsARvRZswAQ0GZeCdmADm41hHQgA7gH5uACi7cBI+gBopM7vKUBKZAD4YANxBciAXyKhIsft1r1kGGY2Dh4ARhMVPmlZVEACfUBIOVRIkLVNfU4zGOtgkLYvCBBsTAA6PEUMrJlrKI8PAp86eAhuAEF4eElSAB5-eAcUAG0oxgMI81iAK0lgAGtUNxS2UZ4AJirY+BA6BaIAXSIAM34wYCh2cBhJTk4+3V8+nKiAemeYKBBObZKfqPhMKD8eBgd7wfiYYgea63Jr3awEIA)上编写代码，专门有一项就叫做`DTS`

你会发现，我们写的代码都自动转换成了typescript类型声明。

当然，这在我们的VS Code编辑器中也能生成的。只需要在`tsconfig.json`文件中加上相关配置即可

```diff
{
  "compilerOptions": {
    "target": "es2020",                                  
    "esModuleInterop": true,                             
    "forceConsistentCasingInFileNames": true,            
    "strict": true,                                      
    "skipLibCheck": true,
    "outDir": "./dist",
+    "declaration": true,
+    "declarationDir": "./types",                                 
  },
  "include": ["src/**/*.ts"],
  "exclude": ["./node_modules", "./dist", "./types"]
}
```

运行`tsc`，最后生成：**\[文件名].d.ts**

```typescript
declare const str = "hello";
type User = {
    id: number;
    name: string;
    show?: (id: number, name: string) => void;
};
declare const u: User;
declare const users: Array<User>;
declare function addUser(u: User): boolean;
```

也就是说，类型并不是真的全部消失了，而是被放到了专门的类型声明文件里。

`.d.ts`结尾的文件，就是类型声明文件。`d`的含义就是`declaration`

其实`typescript`本身就包含**两种文件类型**

1、`.ts`文件：既包含类型信息，又包含可执行代码，可以被编译成`.js`文件后执行，主要是我们编写文件代码的地方

2、`.d.ts`文件：只包含类型信息的类型声明文件，不会被编译成`.js`代码，仅仅提供类型信息，所以类型文件的用途就是提供类型信息

### 类型声明文件的来源

类型声明文件主要有以下三种来源。

*   TypeScript 编译器自动生成。
*   TypeScript 内置类型文件。
*   外部模块的类型声明文件，需要自己安装。

#### 自动生成

只要使用编译选项`declaration`，编译器就会在编译时自动生成单独的类型声明文件。

下面是在`tsconfig.json`文件里面，打开这个选项。

```typescript
{
  "compilerOptions": {
    "declaration": true
  }
}
```

[declaration](https://www.typescriptlang.org/tsconfig#declaration)这个属性还与其他属性有强关联：

*   [`declarationDir`](https://www.typescriptlang.org/tsconfig#declarationDir)：指定生成的声明文件`d.ts`的输出目录

*   [`emitDeclarationOnly`](https://www.typescriptlang.org/tsconfig#emitDeclarationOnly)：只输出 `d.ts` 文件，不输出 JavaScript 文件

*   [`declarationMap`](https://www.typescriptlang.org/tsconfig#declarationMap)：为 `d.ts` 文件创建源映射

#### 内置声明文件

安装 TypeScript 语言时，会同时安装一些内置的类型声明文件，主要是内置的全局对象（JavaScript 语言接口和运行环境 API）的类型声明。这也就是为什么`string`，`number`等等基础类型，Javascript的api直接就有类型提示的原因

内置声明文件位于 TypeScript 语言安装目录的`lib`文件夹内

![image-20240102214329416](./assets/image-20240102214329416.png)

这些内置声明文件的文件名统一为**lib.\[description].d.ts**的形式，其中`description`部分描述了文件内容。比如，`lib.dom.d.ts`这个文件就描述了 DOM 结构的类型。

如果想了解对应的全局对象类型接口，可以去查看这些内置声明文件。

`tsconfig.json`中的配置`target`和`lib`其实就和内置声明文件是有关系的。TypeScript 编译器会自动根据编译目标`target`的值，加载对应的内置声明文件，默认不需要特别的配置。我们也可以指定加载哪些内置声明文件，自定义配置`lib`属性即可:

```typescript
"lib":["es2020","dom","dom.iterable"]
```

> **为什么我们没有安装typescript之前也有提示？**
>
> 这是由于我们的`VS Code`等IDE工具在安装或者更新的时候，已经内置了typescript的lib。一般在`你的VS Code安装路径` -> `resources` -> `app` -> `extensios` -> `node_modules` -> `typescript` 下
>
> 如果你的`VS Code`一直没有升级，就有可能导致本地`VS Code`的`typescript`版本跟不上的情况，如果你的项目目录下，也安装的的有typescript，我们是可以进行切换的。
>
> 在`VS Code`中使用快捷键`ctrl(command) + shift + P`，输入`TypeScript`
>
> ![image-20240102215331260](./assets/image-20240102215331260.png)
>
> 选择`Select Typescript Version...`
>
> ![image-20240102215516047](./assets/image-20240102215516047.png)
>
> 你可以选择使用`VS Code`版本还是项目工作区的版本

#### 外部类型声明文件

如果项目中使用了外部的某个第三方库，那么就需要这个库的类型声明文件。这时又分成三种情况了。

**1、第三方库自带了类型声明文件**

**2、社区制作的类型声明文件**

**3、没有类型声明文件**

没有类型声明这个很容易理解，我们现在不纠结这种情况，而且大多数情况下，我们也不应该去纠结他，关键是1,2两点是什么意思？其实我们下载两个常用的第三方库就能很明显的看出问题。

```shell
npm i axios lodash
```

> 注意：引入模块之前，涉及到模块的查找方式，因此在tsconfig.json中需要配置\*\*[module](https://www.typescriptlang.org/tsconfig#module)\*\*
>
> 对于现代 **Node.js 项目**，我们可以配置`NodeNext`，注意这个配置会影响下面的配置：
>
> ```typescript
> "moduleResolution": "NodeNext",
> "esModuleInterop": true
> ```
>
> 当然，**具体模块化的配置，不同的环境要求是不一样的，有一定的区别**，比如是nodejs环境，还是webpack的打包环境，或者说是在写一个第三方库的环境，对于模块化的要求是不一样的。而且还涉及到模块化解析方式等问题。这里就先不详细深入讲解了
>
> 在**nodejs**环境下，我们先简单配置为`"module":"NodeNext"`
>
> 在**webapck/vite**等打包环境下，设置为：
>
> `"module": "ESNext"`
>
> `"moduleResolution": "bundler"`

引入相关模块：

![image-20240103104705896](./assets/image-20240103104705896.png)

其实打开这两个库的源代码就能发现问题，axios是有`.d.ts`文件的，而lodash没有，也就是说根本没有类型声明，那当然就和提示的错误一样，无法找到模块的声明文件。

第三方库如果没有提供类型声明文件，社区往往会提供。TypeScript 社区主要使用 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)，各种类型声明文件都会提交到那里，已经包含了几千个第三方库。上面代码提示的错误，其实就是让我们到`@types`名称空间去下载lodash对应的类型声明，如果存在的话。当然，你也可以到[npm](https://www.npmjs.com/\~types)上进行搜索。几乎你知道的所有较大的库，都会在上面找到，所以一般来说也要下载或者搜索都比较简单，`@types`开头，`/`后面加上**第三方库原来的名字**即可，比如：

`@types/lodash`，`@types/jquery`，`@types/node`，`@types/react`，`@types/react-dom`等等

```typescript
npm i --save-dev @types/lodash
```

```typescript
import lodash from 'lodash'

const result = lodash.add(1, 2);
console.log(result)
```

![image-20240103120656959](./assets/image-20240103120656959.png)

默认情况下，所有可见的“`@types`”包都会包含在你的编译中。任何包含文件夹中`node_modules/@types`的包都被视为可见。“任何包含文件夹”意味着不仅是项目的直接`node_modules/@types`目录会被搜索，**上层目录中的相应文件夹也会被递归搜索**。

可以通过[typeRoots](https://www.typescriptlang.org/tsconfig#typeRoots)选项设置查找的文件路径，如果指定了`typeRoots`，则只会包含`typeRoots`下的包。例如：

```typescript
{
  "compilerOptions": {
    "typeRoots": ["./typings", "./vendor/types"]
  }
}
```

这个配置文件将会包含`./typings`和`./vendor/types`下的所有包，但不会包含`./node_modules/@types`下的任何包。所有路径都是相对于`tsconfig.json`文件的。

也就是说，如果你要手动指定`typeRoots`，那就需要自己手动指定所有需要查找的目录，如果你的项目中有深层次的目录结构，并且你希望包含其中的类型声明，你需要确保这些目录都被明确地添加到`typeRoots`中。

其实，nodejs本身也没有TypeScript的类型声明，因此你会发现在`.ts`文件中直接引入nodejs相关的模块同样会报错

```typescript
import path from "path"; // error 找不到模块"path"或其相应的类型声明
```

同样，我们直接在[DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)下载即可

```typescript
npm i @types/node -D
```

### 类型声明文件的用途

我们自己当然也能编写类型声明文件，但是声明文件`.d.ts`大多数时候是第三方库一起使用的，我们写代码教学阶段在nodejs环境下，单独去声明`.d.ts`文件没有太大的意义，首先大家要知道这个问题。所以，要使用`.d.ts`声明文件的场景一般是：

1、自己写了一个主要是Javascript代码的第三方库，需要给这写Javascript代码加上类型声明，以便用户使用的时候可以得到类型声明，方便调用API。

2、自己下载了别人写的第三方库，但是没有typescript类型声明，在社区 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)中也没有找到对应的类型声明，但是我们一定要用这个库，可以手动为这个库添加一些简单的类型声明，以免我们自己项目在使用这个第三方库没有类型声明报出错误提示。

3、在做应用项目的时候，需要补充一些全局的类型声明的时候，我们可能需要自己动手写`.d.ts`文件，其实这种情况大多数还是和第2点有关系

# 类型与理解

## any

在TS中，编译时一切都要有类型，如果你和TS类型检查器无法确定类型是什么，默认为`any`。这是兜底的类型，是TS中所有类型的教父。

```javascript
let a: any = 666;
let b: any = ['danger'];
let c = a + b;
```

正常情况下，第三个语句应该在TS中报错才对（谁会去计算一个数字和一个数组之和呢？）

但是如果显示声明了any标注，就不会报错，其实这里的做法就和原生JS的处理一模一样了。

换句话说，如果要使用any，一定要显示标注，如果TS推导出值的类型为any（例如忘记注解函数的参数，或者引入没有类型的JavaScript模块），将抛出运行时异常。

```javascript
let foo; // any

function func(foo, bar) { } // error 参数"foo","bar"隐式具有“any”类型。
```

> 默认情况下，Typescript是宽容的，在推导出类型为any时其实不会报错，如果在`tsconfig.json`中启用了`noImplcitAny`标志，就会遇到隐式any类型时报错。
>
> `noImplcitAny`隶属于TSC的`strict`标志家族，如果已经在`tsconfig.json`中启用了`strict`，那就不需要专门设置`noImplcitAny`标志了，效果是一样的。

有时候我们可能确实需要一个表示任意类型的变量，特别是从javascript代码移植到typescript的时候。比较明显的比如console.log()方法就能接收任意类型的参数。

当然默认情况下，你看到的应该是这样的

```javascript
 log(...data: any[]): void;
```

我们现在能看到类型提示，这是由于VS Code编辑器结合着`lib.dom.d.ts`文件提供的TS支持。

如果已经安装了`@types/node`，可以得到nodejs对于`console.log`函数更加细致的提示：

```javascript
log(message?: any, ...optionalParams: any[]): void;
```

> 关于@types的内容，我们在快速入门中已经讲过。
>
> Node.js 的核心模块和某些第三方模块并不是天然支持Typescript的。这就意味着，如果在 TypeScript 项目中使用这些模块时，编译器无法得知这些模块的类型信息，从而无法提供类型检查和自动补全的功能。比如下面的代码会报错：
>
> ```typescript
> const fs = require('fs'); // error 找不到名称require,需要Nodejs类型定义
> ```
>
> 我们可以手动安装nodejs的TypeScript 社区[DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) 提供的声明文件库。当使用 TypeScript 开发 Node.js 项目时，`@types/node` 库可以为 Node.js 的核心模块和常用的第三方模块提供类型定义，以便在开发过程中获得类型检查和自动补全的支持。
>
> ```javascript
> npm i @types/node -D
> ```
>
> 这样上面代码`const fs = require('fs');`也找到的对应的类型支持，在TS文件中不会再报错了。

总的来说，你可以在 any 类型变量上任意地进行操作，包括赋值、访问、方法调用等等，此时可以认为类型推导与检查是被完全禁用的：

```javascript
let anyVar: any = null;
anyVar.foo.bar.fn();
anyVar[0][1][2].prop;
```

正如我们一开始就强调的\*\*【any兜底的类型，是TS中所有类型的教父】\*\*

> **any能兼容所有类型，也能够被所有类型兼容**

这一作用其实也意味着类型世界给你开了一个外挂，无论什么时候，你都可以使用 any 类型跳过类型检查。当然，运行时出了问题就需要你自己负责了。

any 类型的万能性也导致我们经常滥用它，比如类型不兼容了就 any 一下，类型不想写了也 any 一下，不确定可能会是啥类型还是 any 一下。此时的 `TypeScript` 就变成了令人诟病的 `AnyScript`。

## unknown

> 少数情况下，如果确实无法预知一个值的类型，不要使用any，更合理的方式是使用 unknown

unknown也表示任何值，一个 unknown 类型的变量可以再次赋值为任意其它类型，但只能赋值给 any 与 unknown 类型的变量

```javascript
let a: unknown = 30;
let b = a === 30;

let c: any = 30;
let d:number = c + 10;

let e: unknown = "string";
e = 123;
let f: any = e;
// let f:string = e; // error 不能将类型unknown分配给类型string
//let f = e + 10; //error "e"的类型为"未知"
if(typeof e === "number") {
  let g = e + 10;
}
```

1.  TS不会把任何值推导为`unknown`类型，必须显式注解
2.  `unknown`类型的值可以比较
3.  `unknown`类型的变量可以赋值给`any`或者`unknown`类型的其他变量
4.  但是执行操作时不能假定`unknown`类型的值为某种特定的类型（比如上面的运算，注意和any的区别），必须先向TS证明一个值确实是某个类型，可以使用typeof

简单的说，**any 放弃了所有的类型检查，而 unknown 并没有**。

```javascript
let anyFn:any;
let unknownFn: unknown;

anyFn.foo();
unknownFn.foo(); // error 对象的类型为"unknown"
```

\*\*在类型未知的情况下，更推荐使用 unknown 标注。\*\*这相当于你使用额外的心智负担保证了类型在各处的结构，后续重构为具体类型时也可以获得最初始的类型信息，同时还保证了类型检查的存在。当然，unknown 用起来很麻烦。

......如果本身就出现了不得不使用any或者unknown的情况，没必要太过于纠结使用any还是unknown，归根结底，用哪个完全取决于你自己，毕竟语言只是工具

## boolean与类型字面量

`number`,`boolean`,`string`,`symbol`,`bigint`这些js本身就支持的基础类型使用起来很简单，ts的书写几乎感觉不到和js的差别，而且支持很多种书写的方式，当然中间还隐藏着一些很重要的细节。拿boolean举例来说：

```javascript
let a = true;
var b = false;
const c = true;
let d: boolean = true;
let e: true = true;
let f: false = false;
//let g: true = false; // error 不能将类型false分配给类型true
```

1.  **可以让TS推导出值的类型为boolean（a，b）**
2.  **可以明确的告诉TS，值的类型为boolean（d）**
3.  **可以明确的告诉TS，值为某个具体的boolean值（e，f和g）**
4.  **可以让TS推导出(const)值为某个具体的布尔值（c）**

首先我们常见的写法是1-4（行），要么使用TS自己的类型推导，要么我们自己定义好boolean类型，这是我们开始就介绍的方式。但是，5-7（行）的写法是什么意思？

其实写法也很直观，我们大概也能猜到，**变量e和f不是普通的boolean类型，而是值只为true和false的boolean类型**

> 把类型设为某个值，就限制了e和f在所有布尔值中只能取指定的那个值。这个特性称为类型字面量（type literal）
>
> **类型字面量：仅仅表示一个值的类型**

由于类型字面已经限定了具体的类型true或者false，因此上面代码第7行的错误就可以理解了：

```javascript
let g: true = false; // error 不能将类型false分配给类型true
```

特别注意一下第三行的代码：`const c = true;`，这里的变量c的类型是类型字面量true。

> 因为const声明的基本类型的值，赋值之后便无法修改，因此TS推导出的是范围最窄的类型

## number与bigint

有了上面boolean类型的说明，其他的基本数据类型基本一致

> bigint是ES11(ES2020)新增的一种基本数据类型，在JS中，可以用 Number 表示的最大整数为 2^53 - 1，可以写为 Number.MAX\_SAFE\_INTEGER。如果超过了这个界限，那么就可以用 BigInt 来表示，它可以表示任意大的整数。
>
> 在一个整数字面量后面加 n 的方式定义一个 bigint，或者调用函数 BigInt()
>
> **注意这里强调的问题：ES11（ES2020），如果编译的时候没有指定tsconfig的target（指定代码编译成的版本）和lib（TSC假定运行代码的环境）为es2020以上的版本，或者执行tsc的时候，没有指定--target为es2020以上版本，将会编译报错**

```javascript
let a = 123;
let b = Infinity * 0.10;
const c = 567;
let d = a < b;
let e: number = 100;
let f: 26.218 = 26.218;
// let g: 26.218 = 10; // error 不能将类型10分配给类型26.218

let a1 = 1234n;
const b1 = BigInt(1234);
const b2 = 1234n;;
let d1 = a < a1;
// let e1 = 1234.5n; // error bigint字面量必须是整数
// let f1: bigint = 1234; // error 不能将类型number分配给类型bigint
let g1: bigint = 100n; 
let h1: 100n = 100n;
```

1.  **可以让TS推导出值的类型为number/bigint（a，b，a1，b1）**
2.  **可以明确的告诉TS，值的类型为number/bigint（e，f1）**
3.  **可以明确的告诉TS，值为某个具体的number/bigint值（e，f，g，g1，h1）**
4.  **可以让TS推导出(const)值为某个具体的number/bigint值（c，b2）**

## string

与boolean和number形式是一样的，而且string字符串形式同样有单引号`''`,双引号`""`和模板字符串\`\`的形式

> 模板字符串还可以有其他的作用，这个在后期再给大家介绍

## symbol

symbol 符号是ES6新增的一种基本数据类型。

> \*\*注意：\*\*如果编译的时候没有指定tsconfig的target和lib为es6（ES2015）以上的版本，或者执行tsc的时候，没有指定--target为es2015以上版本，将会编译报错

symbol经常用于代替对象和映射的字符串键，确保使用正确的键，以防键被意外设置。

```javascript
let a = Symbol('a');
let b: symbol = Symbol('a');

console.log(a === b);  // false

let obj = {
  name: 'Symbol',
  [a]: 'jack',
  [b]: function () {
    console.log('ts')
  }
}
console.log(obj);

for (let key in obj) {
  console.log("---", key);
}
```

> Symbol('a')使用指定的名称新建了一个符号，这个符号是唯一的，不与其他任何符号相等，即便再使用相同的名称创建一个符号也是如此。
>
> symbol 属性不参与 `for..in` 循环。`Object.keys()`也会忽略他们

当然 symbol也能进行全局注册：

```typescript
let id1 = Symbol.for('id')

const user = {
  [id1]: 123
}

console.log(user[id1]) // 123
console.log(id1)      // Symbol(id)

let id2 = Symbol.for('id')

console.log(id1 === id2) // true
console.log(user[id2]) // 123
console.log(id2)      // Symbol(id)
```

`Symbol.for()` 方法创建前，会首先搜索 **全局符号注册表** ，看看是否存在一个键值为 `id` 的 **符号值** 。如果存在就会返回已存在的 **符号值** ；否则创建一个新的 **符号值**

但是，如果使用const声明的symbol将会是`unique symbol`类型

```javascript
const c = Symbol('a'); // typeof c
const d: unique symbol = Symbol('a'); // typeof d
//let e: unique symbol = Symbol('a'); // error unique symbol的变量必须为const

console.log(c === c);
console.log(c === d); // error 此比较没有意义，类型typeof c和typeof d没有重叠
```

`unique symbol`类型与其他字面量类型其实是一样的，比如`1`，`true`，`"hello"`，创建的是表示特定符号的类型

## 类型拓宽

类型拓宽（type widening）是理解TS类型推导机制的关键。

> 一般来说，TS在推导类型的时候会放宽要求，故意推导出一个更宽泛的类型，而不限定为每个具体的类型。

声明变量时如果运行以后修改变量的值（例如使用`let`和`var`声明），变量类型将拓宽，从字面值放大到包含该字面量的基础类型

```javascript
let a = 'x';  // string
let b = 123;  // number
let c = true; //boolean
```

然而，使用`const`声明不可变的变量时，情况不同，会自动的把**类型缩窄**：

```javascript
const a = 'x'  // 'x'
const b = 123  // 123
const c = true // true
```

我们当然可以显示的标注类型防止类型拓宽

```javascript
let a:'x' = 'x';   // 'x'
let b:123 = 123;   // 123
let c:true = true; // true
```

不过使用\*\*`const`声明的对象，并不会缩窄推导的类型\*\*

```typescript
const obj = {
  b: 123  // b是number类型
}
```

因为Javascript对象是可变的，所以在Typescript看来，创建对象之后你可能会更新对象

## null与undefined

在JavaScript中，`null`与`undefined`都表示缺少什么，Typescript也支持这两个值，并且都有各自的类型，类型名称就是null与undefined。

这两个类型比较特殊，在TS中，`undefined`类型只有`undefined`一个值，`null`类型也只有`null`一个值。

我们在写JavaScript的时候，这两个在语义上有细微的差别，`undefined`一般表示尚未定义，而`null`表示缺少值。

`null`与`undefined`在**没有开启`strictNullChecks`检查的情况下**（tsconfig.json中设置了`strict:true`默认开始，如果想关闭，可以设置`strictNullChecks:false`），**会被视为其他类型的子类型**，比如string类型会被认为包含了`null`与`undefined`

> `null`与`undefined`也是单独的类型是带有Javascript思维，在遇到复杂结构的时候经常会思考遗漏的问题。最重要的就是忽略类型兼容性的问题。

```typescript
const temp1:undefined = undefined;
const temp2: null = null;

const temp3: string = null; // 仅在关闭了strictNullChecks时才成立
const temp4: string = undefined; // 仅在关闭了strictNullChecks时才成立

let temp5 = undefined; // any
let temp6:string = null; // 仅在关闭了strictNullChecks时才成立

// 仅在关闭了strictNullChecks时才成立
function getStr(): string { 
  if(Math.random() > 0.5) {
    return null
  }
  return "hello";
}

type User = {
  name: string;
  age: number;
};

function getUser(): User {
  if (Math.random() > 0.5) { 
    return null;
  }
  return {
    name: "John",
    age: 30,
  }
}
```

## void

在JavaScript中，`void`有特殊的用法，比如

```javascript
<a href="javascript:void(0)">点击</a>
```

我们在界面经常这样写来表示阻止a标签的默认行为.

这里的 `void(0)` 等价于 `void 0`，即 `void expression` 的语法，我们可以使用它来执行一个立即执行函数（IIFE）

```javascript
void function(){
  alert(111);
}();
```

在Typescript中，`void`也表示一种类型，用于描述一个内部没有 `return` 语句，或者没有显式 `return` 一个值的函数的返回值，如：

```javascript
function fn1() {}
function fn2() {
  return;
}
function fn3() {
  return undefined;
}

let m1 = fn1();
let m2 = fn2();
let m3 = fn3();
console.log(m1, m2, m3);
```

`fn1` 与 `fn2` 的返回值类型都会被隐式推导为 `void`，只有显式返回了 `undefined` 值的 `fn3` 其返回值类型才被推导为了 `undefined`

> **注：**`fn3`只有在`tsconfig.json`中开启了`strictNullChecks:true`的情况下，其返回值类型才会被推导为`undefined`，如果没有开启`strict`模式，或者关闭了`strictNullChecks`，fn3函数的返回值类型会被默认推导为`any`

虽然 fn3 的返回值类型会被推导为 undefined，但仍然可以使用 void 类型进行标注

```javascript
function fn3():void {
  return undefined;
}
```

`undefined` 能够被赋值给 `void` 类型的变量，就像在 JavaScript 中一个没有返回值的函数会默认返回一个 `undefined` ，其实主要还是为了兼容性。但是，在`strict`模式下，null 类型会报错，除非关闭`strictNullChecks`

```javascript
function fn3():void {
  return undefined;
}
function fn4():void {
  return null; // error 不能将类型null分配给类型void，关闭strictNullChecks不报错
}

let v1: void = undefined;
let v2: void = null; // error 不能将类型null分配给类型void，关闭strictNullChecks不报错
```

## 对象字面量

### 对象字面量

按照我们之前基础类型的惯性思维，在Typescript使用类型描述对象应该是下面这个样子：

```javascript
let a: object = {
  b:'hello'
}
```

但是访问b的时候就会发生错误

```javascript
console.log(a.b); //error 类型object上不存在属性"b"
```

为什么把一个变量声明成object类型，却做不了任何操作呢？

**其实object类型对值并不了解，就只能表示该值是一个JavaScript对象，仅此而已**。因此，当我们输入

```javascript
a. 
```

Typescript不会有任何提示。

如果我们不显示注解，直接让Typescript推导

```javascript
let a = {
  b:'hello'
}
console.log(a.b);
```

![image-20231206112616176](./assets/image-20231206112616176.png)

这其实就是**对象字面量**的语法，当然除了让Typescript推导出对象的解构，我们可以自己进行明确的描述

```javascript
const a: {b: string} = {
  b:'hello'
}
console.log(a.b);

const user: {
  name: string
  age: number
} = {
  name: 'jack',
  age: 18
}
console.log(user.name)
```

> 与前面讲的基本类型不同，使用**const声明对象不会导致Typescript把推导的类型缩窄**。这是因为JavaScript对象是可变的，所以在JavaScript看来，创建对象之后你可能会更新对象的字段

### 可选符号`?`

默认情况下，Typescript对对象的属性要求十分的严格，如果声明对象有个类型为string的属性name和类型为number的属性age，Typescript将预期对象有这么两个属性。而且有且仅有这两个属性，如果缺少name和age属性，或者多了其他属性，Typescript将报错

```javascript
// 类型 "{ name: string; }" 中缺少属性 "age"，但类型 "{ name: string; age: number; }" 中需要该属性
let user: {
  name: string
  age: number
} = {
  name: 'jack',
  // age: 18
}

// error "类型“{ name: string; age: number; }”上不存在属性“sex”
user.sex = "男";
```

我们可以通过可选符号修饰符`?`告诉Typescript某个属性是可选的

```javascript
let user: {
  name: string
  age?: number
  sex?: string
} = {
  name: 'jack'
}
```

> 注意：如果标注为**可选**属性，那么这个属性的类型其实是：`类型 | undefined`，也就是说，`age?:number`，其实真正的应该是`age?:number | undefined`

### readonly

除了修饰符可选符号(`?`)之外，还可以使用`readonly`修饰符把字段标记为只读

```javascript
let user: {
  readonly name: string
  age: number
} = {
  name: 'jack',
  age: 18
}
user.age = 19;
user.name = 'tom'; //error 无法为 "name" 赋值，因为它是只读属性
```

> readonly不仅仅可以修饰对象的属性，数组，元祖和类中都可以使用readonly

## 类型别名与接口

我们使用let，const，var为某个值声明变量名，也就是这个值的别名，那么类似的，在Typescript中，可以为类型声明别名

```javascript
type Age = number;
type Person = {
  name: string
  age: Age
}
```

Age就是一个number，因此可以让Person的解构定义更容易理解。**约定俗成的，一般类型别名的首字母大写**

不过**Typescript无法推导类型别名，因此必须显式注解**。

和使用let声明变量一样，**同一种类型不能声明两次**

```javascript
type Color = "red";
type Color = "blue"; // error 标识符Color重复
```

而且和let，const一样，**类型别名采用块级作用域**，每一块代码和每一个函数都有自己的作用域，作用域内部的类型别名将遮盖外部的类型别名

```javascript
type Color = "red";

if (true) { 
  type Color = "blue"; // 不报错
  let color: Color = "blue";
}
let color: Color = "red";
```

当然，类型别名现在对我们最有用的地方就是减少重复输入复杂的类型。

我们上面声明对象类型要么类型推导，要么使用对象字面量，但是使用类型字面量书写又难看，而且也不方便，如果有多个同样类型的对象，这太麻烦了，类型别名就很简单的解决了这个问题

```javascript
type User = {
  name: string
  age: number
}

let user1: User = {
  name: 'jack',
  age: 18
}

let user2: User = {
  name: 'tom',
  age: 19
}
```

当然类型别名还能嵌套

```javascript
type Address = {
  province: string
  city: string
}
type User = {
  name: string
  age: number
  address: Address
}

let user1: User = {
  name: 'jack',
  age: 18,
  address: {
    province: '四川',
    city: '成都'
  }
}

let user2: User = {
  name: 'tom',
  age: 19,
  address: {
    province: '云南',
    city: '昆明'
  }
}
```

类型别名并不能由TS自动的推导出来，必须手动声明，或者也能使用类型断言

```typescript
function getUser(): User{ 
  return {
    name: 'John',
    age: 30,
    address: {
      province: '四川',
      city: '成都'
    }
  } as User
}
```

**对于定义比较复杂结构，接口和类型别名基本的作用一致**，上面的类型别名的代码完全可以使用接口进行替换。而且就算是交叉使用也不存在问题

```typescript
type Address = {
  province: string
  city: string
}
interface User  {
  name: string
  age: number
  address: Address
}
```

这里只讲解接口的基本用法，接口其实是面向对象中的概念，我们放在后面的课程学习，而且接口和类型别名之间虽然80%的情况可以互换使用，但是还是有很重要的区别，放在后面一起讲解。

## 结构化类型

Typescript的对象类型表示**对象的结构**。这是一种设计选择，JavaScript采用的是**结构化类型**，Typescript直接沿用，没有采取名义化类型

> 在**结构化类型**中，类型的兼容性是根据其结构或成员来确定的，而不是依赖于类型的名称或标识符。换句话说，如果两个对象具有相同的结构，即它们具有相同的属性和方法，那么它们可以被认为是相同类型或兼容的类型，即使它们的名称不同。在某些语言中也叫做**鸭子类型(鸭子辨型)**（意思是不以貌取人）
>
> 相比之下，**名义化类型**的兼容性是根据类型的名称或标识符来确定的。在名义化类型系统中，即使两个对象具有相同的结构，如果它们的名称或标识符不同，它们被认为是不同的类型。
>
> 结构化类型通常用于动态类型语言，如JavaScript，而名义化类型通常用于静态类型语言，如Java或C++。

```typescript
type Person = {
  name: string;
  age: number;
}

type Animal = {
  name: string;
  age: number;
}

const person: Person = {
  name: 'John',
  age: 10
}

const animal: Animal = person

function greet(person: Person) {
  console.log(`Hello, ${person.name}`)
}

greet(animal)
```

Person类型能够赋值给Animal类型，如果是Java等后端程序员会觉得这样做不可思议，但是其实将类型去掉，看看编译之后的结果，就能理解了，无非就是简单的对象传值，名字并不是最重要的。

```javascript
"use strict";
const person = {
    name: 'John',
    age: 10
};
const animal = person;
function greet(person) {
    console.log(`Hello, ${person.name}`);
}
greet(animal);
```

同样的，就算是class类，一样是结构化类型

```javascript
class User { 
  constructor(
  	public firstName: string,  // public 是this.firstName=firstName的简写形式
    public lastName: string, 
    public age:number) { 
  }
}

class Person { 
  constructor(public firstName: string, public lastName: string, public age:number) { 
  }
}

let a = new Person('lily','smith',20);
let b = new User('john','matt',21);
a = b;
```

## 装箱与拆箱类型

在写javascript的时候，如果暂时还不知道要给对象赋值什么属性，我们经常写成下面这个样子

```javascript
let obj = {};
```

在typescript中，`{}`也可以用来表示类型，一般叫做空对象字面量表示

```javascript
let obj:{}
```

可能我们也会这么想，仅仅就只是声明一个对象，后面再给这个对象赋值具体的属性。

但是，`{}`看似不起眼，实际上比之前的object作用范围还要大,object至少规定了需要的是一个对象，而`{}`连基础类型都能复制，`{}`其实和`Object`作用基本一样

```typescript
let obj1: {} = {name: 'John'};
let obj2: {} = 123;
let obj3: {} = "hello";
let obj4: object = {name: 'John'};
let obj5: object = 123; // Error
```

JavaScript 原型链折磨过的同学应该记得，原型链的顶端是 Object 以及 Function，这也就意味着所有的原始类型与对象类型最终都指向 Object，在 TypeScript 中就表现为 Object 包含了所有的类型

```javascript
const temp1: Object = { name: 'jack' };
const temp2: Object = () => {};
const temp3: Object = [];
const temp4: Object = new String("hello");
const temp5: Object = "world";
const temp6: Object = 123;
const temp7: Object = true;
const temp8: Object = Symbol("a");

// 关闭strictNullChecks，下面也成立
const temp9: Object = undefined;
const temp10: Object = null;
const temp11: Object = void 0;

// const tmp1: object = {};
// const tmp2: object = "world"; // error
// const tmp3: object = 123;     // error
```

和 Object 类似的还有 Boolean、Number、String、Symbol，这几个**装箱类型（Boxed Types）** 同样包含了一些超出预期的类型。以 String 为例，它同样包括 undefined、null、void，以及代表的 **拆箱类型（Unboxed Types）** string

```typescript
let str1: string = "Hello World";
let str2: String = "Hello World";

let str3: String = new String("Hello World");
// let str4: string = new String("Hello World"); // Error

str2 = str1;
// str1 = str2; // Error

// 之前的类型字面量一样有这样的父子类型兼容问题
let str5: "Hello World" = "Hello World";
str2 = str5;
// str5 = str2; // Error
```

> **在任何情况下，你都不应该使用这些装箱类型**

下图表示几种对象表示不同的值是否有效：

| 值                     | object | {} | Object |
| --------------------- | ------ | -- | ------ |
| `{}`                  | 是      | 是  | 是      |
| `[]`                  | 是      | 是  | 是      |
| `function(){}`        | 是      | 是  | 是      |
| `new String('hello')` | 是      | 是  | 是      |
| `'a'`                 | 否      | 是  | 是      |
| `123`                 | 否      | 是  | 是      |
| `Symbol('a')`         | 否      | 是  | 是      |
| `null`                | 否      | 否  | 否      |
| `undefined`           | 否      | 否  | 否      |

## 联合(并集)类型`|`

有时候一个类型，可能会是string，也有可能是number，或者这个类型，并不仅仅就是一个类型字面量的值，我们希望可以限定是多个值，那这个时候我们应该怎么表示呢？

```javascript
type Width = number | string;
const width1: Width = 100;
const width2: Width = "100px";

type Color = "red" | "blue" | "green";
const color1: Color = "red";
const color2: Color = "blue";
const color3: Color = "green";
```

同样的，如果是对象类型，一样可以

```javascript
type Student = { name: string, score: number };
type Teacher = { name: string, age: number, subject: string };
type Person = Student | Teacher;

const person1: Person = { name: "jack", score: 100 };
const person2: Person = { name: "jack", age: 18, subject: "math" };
const person3: Person = { name: "jack", age: 18, subject: "math", score: 100 };
const person4: Person = { name: "jack" }; // error
```

由于是联合，从上面的代码中就可以看出，Person类型可以是Student类型的值，也可以是Teacher类型的值，甚至两者兼具结构合并之后的值也行。当然，你也不能两个都不是，所以person4报错

但是使用对象的联合类型很容易让我们产生疑惑。上面的person1和person2对象都好说，取的是联合，所以我们可以要么是Student，要么可以是Teacher。要么其实我们可以两个都是，所以person3这样赋值是没有问题的。

但是要取值的时候就会发生问题

```typescript
const person3: Person = { name: "jack", age: 18, subject: "math", score: 100 };

console.log(person3.name);
console.log(person3.age);   // error 类型Person上不存在属性age
console.log(person3.score); // error 类型Person上不存在属性score
```

虽然Student类型和Teacher类型的联合都能赋值给person3，但是实际在使用的时候Student有的属性，Teacher并不一定有，反过来也一样，因此只能调用两者共同的属性`name`。

> 如果联合不相交，那么值只能属于联合类型中的某个成员，不能同时属于每个成员。

联合类型我们非常常用，无论是在声明类型别名，对象字面量或者函数中都能用到

```javascript
type Color = "黑色" | "白色" | "褐色" | "花色"
type Breed = "英短" | "中华田园猫" | "暹罗猫" | "孟买猫"
type Cat = {
  name: string
  age: number
  gender: "公猫" | "母猫"
  color?: Color
  breed?:Breed
}

const cat: Cat = {
  name: "Tom",
  age: 11,
  gender: "公猫",
  color: "黑色"
}
cat.breed = "中华田园猫";
```

## 交叉(交集)类型`&`

交叉类型和符号的意思相似，就表示and的意思，把`&`相交的组合起来，值需要全部满足相交组合的类型

```javascript
type Student = { name: string, score: number };
type Teacher = { name: string, age: number, subject: string };
type User = Student & Teacher;
const user1: User = { name: "jack", age: 18, subject: "math"}; // error 缺少属性"score"
```

虽然有时候口头上经常会说交集类型，但是在教学的时候，我并不是太喜欢把`&`符号称为交集，叫做交叉应该更容易理解一些，不容易给大家造成思想误区。

就拿上面的类型来说，`A&B` ---->  一说交集应该是，`type C = {name:string}` 才对啊，最后得到的好像是我记忆中数学的联合类型啊？不用对你的记忆怀疑，你的记忆是对的，你可以把锅丢给翻译

为了便于理解，你可以这样想：**C既符合A也符合B，所以是A和B的“交叉”**，有了这样的理解，下面出现的一些情况，我们才能更好的理解

相比联合类型，交叉类型的范围就没有那么广泛了，因为你不可能把具体的值使用`&`组合，这样意义也就混乱了

```javascript
type Width = number & string; // never类型
```

> `number` 和 `string` 没有什么交集，因此根本无法给变量赋值，交叉类型始终交叉的是类型，类型字面量或者基础类型，在做类型交叉的时候没有任何意义，因此得到的结果是never。具体类型never类型的使用我们后面讲解

其实，对象字面量类型一样会有这样的效果

```typescript
type P = {
  name: string
  sex: string
}
type T = {
  name: string
  age:number
}
type PT = P & T

const a: PT = {
  name: 'jack',
  sex:'男',
  age:11
}
```

如果有同名属性，并且类型一样，就会直接合并，但是如果类型不一样呢？

```diff
type P = {
  name: string
  sex: string
}
type T = {
+  name: number
  age:number
}
type PT = P & T

const a: PT = {
+  name: 'jack', // error 不能将类型“string”分配给类型“never”
  sex:'男',
  age:11
}
```

不过我们可以使用交集类型的特性，达到一些我们需要的效果。

比如，我们可能有一个联合类型，在实际开发中，可能这个联合类型我们并不知道有哪些，或者可能这个联合类型直接赋值给另外一个类型的时候会报错，我们可以使用`&`运算符对其进行约束

```typescript
type params = string | number | boolean;
type pt = params & string;
```

当然我们现在代码很简单，只能简单模拟这个情况，讲到一些类型工具之后我们再来看一些复杂情况

比如，我们还能使用交叉类型来实现类似于继承的效果

```javascript
type Goods = {
  id: number
  name: string
  price: number
}

type Cart = Goods & {
  count: number
}

type Order = Goods & {
  count: number
  totalPrice: number
}

const goods: Goods = {
  id: 1,
  name: 'goods',
  price: 100
}

const cart: Cart = {
  id: 1,
  name: 'goods',
  price: 100,
  count: 1
}

const order: Order = {
  id: 1,
  name: 'goods',
  price: 100,
  count: 1,
  totalPrice: 100
}
```

## 细化:类型的控制流分析

Typescript有非常强大的类型推导能力，不单单有之前我们提到的类型拓宽，还可以类型收缩，比如在类型拓宽中，我们就提到了const声明的变量会自动的转变为类型字面量。当然这仅仅是冰山一角，Typescript甚至可以随着你的代码逻辑，不断地尝试窄收窄，这一能力称之为**类型的控制流分析**（也可以简单的理解为就是类型推导）

> 有些人也把**类型的控制流分析**简称为**类型收缩(收窄)**，但是这种称呼容易和const声明类型的类型收窄引起混淆。
>
> 不过怎么称呼无所谓，在具体的语境中，能理解就行。

```javascript
function parse(value: number | string | boolean | null | undefined) {
  if (typeof value === "number") {
    return value * 2;       // number
  } else if (typeof value === "string") {
    return `hello ${value}`; // string
  } else if (typeof value === "boolean") {
    return !value;            // boolean
  } else {
    return value;             // null | undefined
  }
}
```

> 你可以把整个流程控制想象成一条河流，从上而下流过你的程序，随着代码的分支分出一条条支流，在最后重新合并为一条完整的河流。
>
> **在类型控制流分析下，每流过一个if分支，后续联合类型的分支就会少一个，因为这个类型已经在这个分支处理过了，不会进入下一个分支**

## `typeof`:类型查询

上面的代码中，我们使用了在JavaScript很常用的一个操作符`typeof`，在JavaScript中，我们常常用`typeof`来检查变量类型，通常会返回`"string"`/`"number"`/`"boolean"`/`"function"`/`"object"`等值。

在Typescript中给`typeof`操作符还赋予了新的功能：**类型查询（Type Query Operator）**

简单来说，可以通过`typeof`获取自动推导的类型，给`typeof`一个值，就可以帮你推导出这个值的类型

```javascript
let temp1 = "hello1";
const temp2 = "hello2";
const temp3 = null;
const temp4 = (a: string) => a.toUpperCase();

type Temp1 = typeof temp1; //string
type Temp2 = typeof temp2; //hello2
type Temp3 = typeof temp3; //null
type Temp4 = typeof temp4; // (a: string) => string
```

对象也是可以的

```javascript
const user = {
  name: 'jack',
  age: 18,
  address: {
    province: '四川',
    city: '成都'
  }
}

type User = typeof user;

const person: User = {
  name: 'jack',
  age: 18,
  address: {
    province: '四川',
    city: '成都'
  }
}
```

## `instanceof`实例判断

`typeof`类型检查只能判断`"string"`/`"number"`/`"boolean"`/`"function"`/`"object"`等值。如果遇到了具体的对象类型判断就无能为力了，因此，可以使用`instanceof`关键字

```typescript
class Animal { 
  eat() {
    console.log('animal eat')
  }
}

class Dog extends Animal {
  eat() {
    console.log('dog eat')
  }
  bark() {
    console.log('dog bark')
  }
}

class Cat extends Animal {
  eat() {
    console.log('cat eat')
  }
  meow() {
    console.log('cat meow')
  }
}

function feedAnimal(animal: Animal) {
  if (animal instanceof Dog) {
    animal.bark(); // Dog
  }
  else if (animal instanceof Cat) {
    animal.meow(); // Cat
  }
  else {
    animal.eat(); // Animal
  }
}

feedAnimal(new Dog())
```

## `in`：属性检查

JavaScript 语言中，`in`运算符用来确定对象是否包含某个属性名

```typescript
const obj = { a: 123 };

if ('a' in obj) {
  console.log('有a属性');
}
```

在Typescript中，`in`**检查对象是否具有特定的属性，并使用该属性区分不同的类型**。**它通常返回一个布尔值，表示该属性是否存在于该对象中**。

```typescript
type Circle = {
  kind: 'circle';
  radius: number;
}

type Rectangle = {
  kind: 'rectangle';
  width: number;
  height: number;
}

type Triangle = {
  kind: 'triangle'
  base: number;
  height: number;
}

type Shape = Circle | Rectangle | Triangle;


function printArea(shape: Shape) {
  if ('radius' in shape) {
    console.log(Math.PI * shape.radius ** 2);
  }
  else if('width' in shape){
    console.log(shape.width * shape.height);
  }
  else {
    console.log(shape.base * shape.height / 2);
  }
}
```

## 字面量类型检查(可辨识联合类型)

再结合着对象的联合类型来看一下问题：

```typescript
type UserTextEvent = { value: string, target: HTMLInputElement};
type UserMouseEvent = { value: number, target: HTMLButtonElement};
type UserEvent = UserTextEvent | UserMouseEvent;

function handle(event: UserEvent) { 
  if (typeof event.value === "string") {
    console.log(event.value)   // event.value类型为string
    console.log(event.target); // event.target类型为 HTMLInputElement | HTMLButtonElement
  } else {
    console.log(event.value)   // event.value类型为number
    console.log(event.target); // event.target类型为 HTMLInputElement | HTMLButtonElement
  }
}
```

`event.value`的类型可以顺利的细化，但是`event.target`却不可以，因为handle函数的参数是`UserEvent`。联合之后的`UserEvent`，其实类似于：

```typescript
type UserEvent = {
  value: string | number,
  target: HTMLInputElement | HTMLButtonElement
}
```

也就是当`value:string`的时候，`target`可以选择`HTMLInputElement | HTMLButtonElement`

也就是当`value:number`的时候，`target`也可以选择`HTMLInputElement | HTMLButtonElement`

因此，Typescript需要一种更可靠的方式，明确对象的并集类型的具体情况。

最常见的方式是，使用**字面量类型进行标记**，这样具体有值的情况下，就相当于在进行值的判断，这样Typescript就能很精确的推导出，具体的对象并集类型到底是哪个类型了

```typescript
type UserTextEvent = { type:"TextEvent", value: string, target: HTMLInputElement};
type UserMouseEvent = { type:"MouseEvent", value: number, target: HTMLButtonElement};
type UserEvent = UserTextEvent | UserMouseEvent;

function handle(event: UserEvent) { 
  if (event.type === "TextEvent") {
    console.log(event.value)   // event.value类型为string
    console.log(event.target); // event.target类型为 HTMLInputElement
  } else {
    console.log(event.value)   // event.value类型为number
    console.log(event.target); // event.target类型为 HTMLButtonElement
  }
}
handle({ type: "TextEvent", value: "hello", target: document.getElementsByTagName("input")[0] });
```

> 一般像这种多个类型的联合类型，并且多个类型含有一个公共可辨识的公共属性的联合类型，还有一个专门的称呼\*\*"可辨识联合类型"\*\*

**可辨识联合类型**对初学者有实际的指导作用，我们在创建类型的时候，就需要想着**最好创建带有可辨识的联合类型，而不是可选字段**

比如，有这样的情况，如果是`circle`的时候，有`radius`属性，如果是`rect`情况，有`width`和`height`属性。对于初学者，很有可能创建成下面的类型：

```typescript
type Shape = {
  kind: "circle" | "rect"
  radius?: number
  width?: number
  height?: number
}

function area(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2; // error shape.radius可能未定义
    case "rect":
      return shape.width * shape.height; // error shape.width，shape.height可能未定义
  }
}
```

上面这种方式kind字段没有与其他字段建立关系，因此，不能保证可选属性是否有值。所以报出了未定义的错误(当然在后面的学习中我们可以使用非空断言`!`处理)。

可辨识的联合类型是一种更好的处理方式：

```typescript
type Circle = { kind: "circle", radius: number }
type Rect = { kind: "rect", width: number, height: number }
type Shape = Circle | Rect;

function area(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rect":
      return shape.width * shape.height;
  }
}
```

## 自定义守卫(谓语动词 is)

自定义守卫是指通过 `{形参} is {类型}` 的语法结构，来给**返回布尔值的条件函数**赋予类型守卫的能力

```typescript
function isString (input: any) {
  return typeof input === 'string';
}
function isNumber (input: any) {
  return typeof input === 'number';
}

function foo (input: string | number) {
  if (isString(input)) {
    console.log(input) // 依然是 string | number
  } 
  else if (isNumber(input)) {
    console.log(input) // 依然是 string | number
  }
}
```

**类型收窄只能在同一的函数中**，如果在不同的函数中就不起作用。

只要我们加上谓语动词：

```typescript
function isString (input: any): input is string {
  return typeof input === 'string';
}
function isNumber (input: any): input is number {
  return typeof input === 'number';
}

function foo (input: string | number) {
  if (isString(input)) {
    console.log(input) // string
  } 
  else if (isNumber(input)) {
    console.log(input) // number
  }
}
```

自定义类型守卫在我做一些比较复杂类型判断的时候比较有用

```typescript
type Box = {
  _v_isBox: boolean,
  value: any,
}

function isBox(box: any): box is Box { 
  return box && box._v_isBox === true;
}

function unWrapBox(box: Box) {
  return isBox(box) ? box.value : box;
}
```

上面的这个代码，其实就是简单模拟了一下Vue3中[isRef](https://github.com/vuejs/core/blob/main/packages/reactivity/src/ref.ts#L97)和[unRef](https://github.com/vuejs/core/blob/main/packages/reactivity/src/ref.ts#L234)的ts代码

```typescript
export function isRef(r: any): r is Ref {
  return !!(r && r.__v_isRef === true)
}

export function unref<T>(ref: MaybeRef<T> | ComputedRef<T>): T {
  return isRef(ref) ? ref.value : ref
}
```

其实前面讲的`字面量的类型检查`，`typeof`，`instanceof`，`in`以及`自定义守卫`在Typescript中有统一的称呼，都叫做**类型守卫**，其目的其实都是在控制流分析的时候，帮助typescript收紧类型，便于推断

## never

`never`类型根据其英文翻译，就表示`从来没有`，`绝不`。其实之前已经见到过这个类型

```typescript
type A = string & number; // never
```

我们之前不是讲过有`null`，`undefined`和`void`类型吗？这三个都是有具体意义的，也表示具体的类型，`undefined`表示尚未定义，`null`表示缺少值，甚至是`void`就表示一个空类型，就像没有返回值的函数使用 void 来作为返回值类型标注一样。

而 never 才是一个“什么都没有”的类型，它甚至不包括空的类型，严格来说，**never 类型不携带任何的类型信息**。

比如下面的联合声明：

```javascript
type Foo = string | number | boolean | undefined | null | void | never;
```

我们把常见的基础类型都放入到了联合声明中，但是将鼠标悬浮在类型别名之上，你会发现这里显示的类型是：`string | number | boolean | void | null | undefined`，`never`直接被无视掉了。

> 注意：这个特性在以后的类型编程条件判断中经常会被用到，使用never来填充数据

在typescript的类型系统中，`never` 类型被称为 **Bottom Type**，是**整个类型系统层级中最底层的类型**

如果说`any`，`unknown`是其他每个类型的父类型，那么`never`就是其他每个类型的子类型。

这意味着，**never类型可以赋值给其他任何类型，但是反过来，却行不通**

通常我们不会显式地声明一个 `never` 类型，这是没有任何意义的，它主要被类型检查所使用。

不过在实际工作中，特别是在团队开发中，我们可以利用never的特性与类型的控制流分析，让typescript做出更合理的处理

```typescript
type Method = "GET" | "POST";

function request(url: string, method: Method) {
  if (method === "GET") {
    console.log(method); // GET
    // todos...
  }
  else if (method === "POST") {
    console.log(method); // POST
    // todos...
  }
  else {
    console.log(method) // never
  }
}
```

上面的代码没有什么问题，但是如果某一天，`Method`类型加入了新的联合类型，比如`type Method = "GET" | "POST" | "PUT" | "DELETE";`，特别是在团队开发中，这个时候，request函数是没有任何感知的。

```typescript
type Method = "GET" | "POST" | "PUT" | "DELETE";

function request(url: string, method: Method) {
  if (method === "GET") {
    console.log(method); // GET
    // todos...
  }
  else if (method === "POST") {
    console.log(method); // POST
    // todos...
  }
  else {
    const _neverCheck: never = method;
    throw new Error(`不知道的类型: ${_neverCheck}`);
  }
}
```

将代码修改为现在的这个样子，虽然现在有报错了，**`method`根据类型流分析，还剩下`"PUT" | "DELETE"`类型，所以不能赋值给`never`类型**。但是将错误扼杀在摇篮中，才是在团队项目中想要的结果，而不是等运行了，才去一个个排查，特别是这种隐藏的bug，在团队的成千上万行代码与模块中，去找到这个问题，是非常痛苦的问题。

> 这种方式也叫做**穷举式检查**，积极的对不期望的情况进行错误处理，在编译时就捕获未处理的情况。而不是默默地忽略它们

比如，前面的代码，我们也可以进行修改：

```typescript
type Circle = { kind: "circle", radius: number }
type Rect = { kind: "rect", width: number, height: number }
type Shape = Circle | Rect;

function area(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rect":
      return shape.width * shape.height;
    default:
      const _neverCheck: never = shape; 
      throw new Error("Invalid shape type");
  }
}
```

如果新加一个类型`const _neverCheck: never = shape;` 这行代码就会报错，因为控制流分析并没有完全结束

```diff
type Circle = { kind: "circle", radius: number }
type Rect = { kind: "rect", width: number, height: number }
+type Triangle = { kind: "triangle", base: number, height: number }
type Shape = Circle | Rect | Triangle;

function area(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rect":
      return shape.width * shape.height;
+    case "triangle":
+      return shape.base * shape.height / 2;
    default:
      const _neverCheck: never = shape; 
      throw new Error("Invalid shape type");
  }
}
```

还有在某些情况下使用 never 确实是符合逻辑的，比如一个只负责抛出错误的函数：

```typescript
function fn():never { 
  throw new Error("error");
}
```

在类型流的分析中，一旦一个返回值类型为 `never` 的函数被调用，那么下方的代码都会被视为无效的代码：

```typescript
function fn():never { 
  throw new Error("error");
}

function foo(n: number) { 
  if (n > 10) { 
    fn();
    let name = "jack"; // 检测到无法访问的代码。ts(7027)
    console.log("hello")
  }
}
```

`never`类型在我们后面讲解的条件类型中也可以做出很有意思的处理

## 数组

数组类型有两种声明方式：

```typescript
类型[]
或者
Array<类型>
```

```typescript
let a = [1, 2, 3];
var b = ["a", "b"];
const c: boolean[] = [true, false];
const d: string[] = ["a", "b"];

let e = [1, "a"];
const f: (number | string)[] = [2, "b"];

a.push(4);
// a.push("a"); //error
d.unshift("c");

f.push(3);
// f.push(true); //error
```

**一般情况下，数组应该保持同质。**

也就是说，不要在同一个数组中存储不同类型的值，存数值的，就是存数值的数组，存字符串的，就是存字符串的数组。设计程序时要规划好，保持数组中的每个元素都具有相同的类型。

虽然这样让数组变得不灵活了，不过这就是类型语言和javascript这种灵活语言的区别。如果不这么做，我们需要做一些额外的工作，让typescript相信我们执行的操作是安全的。

比如上面的`e`或者`f`，如果我们想映射这个数组，把字母变成大写，把数字变成乘以2：

```javascript
let g = [1, "a"];
g.map(item => { 
  if(typeof item === 'number') {
    return item * 2
  }
  return item.toUpperCase();
})
```

为此，必须使用typeof检查每个元素的类型，判断元素是数字还是字符串，然后再做相应的操作

**对象字面量当然也能和数组一起使用**

```typescript
const users: {
  name: string;
  age: number;
}[] = [
  {
    name: "John",
    age: 30,
  },
  {
    name: "Jane",
    age: 25,
  },
];
```

当然写成类型别名或者接口肯定可读性更高一些

```typescript
type User = {
  name: string;
  age: number;
};

const users: Array<User> = [
  {
    name: "John",
    age: 30,
  },
  {
    name: "Jane",
    age: 25,
  },
];
```

**一般情况下，初始化一个空数组，数组的类型为`any`**

> **注意：如果**启用了 `strictNullChecks` 配置，同时**禁用**了 `noImplicitAny`，声明一个空数组，那么这个未标明类型的数组会被推导为 `never[]` 类型

```javascript
const arr = []; // any[]
arr.push(1);
arr.push("a");
```

\*\*注意：\*\*当这样的数组离开定义时所在的作用域后，TypeScript将最终确定一个类型，不再扩展。

在实际工作中，可以很好的利用这一特性

```javascript
function fn() { 
  const arr = []; // any[]
  arr.push(1);
  arr.push("a");
  return arr; // (string | number)[]
}

const myArr = fn();
// myArr.push(true); // error
```

`readonly`修饰符也可以用来修饰数组，用于创建不可变的数组，只读数组和常规数组没有多大差别，只是不能就地更改。如果想创建只读数组，需要显示的注解类型。

```javascript
const arr: readonly number[] = [1, 2, 3];
const myArr1 = arr.concat(4);
console.log(myArr1);

const myArr2 = arr.filter(item => item % 2 === 0);
console.log(myArr2)

const myArr3 = arr.slice(0, 2);
console.log(myArr3);

// arr[3] = 4;  // error 类型“readonly number[]”中的索引签名仅允许读取。
// arr.push(4); // error 类型“readonly number[]”上不存在属性“push”
// arr.splice(0,2) // error 属性splice在类型readonly number[]上不存在，你是否指的是slice
```

在只读数组中，只能使用非变型方法，例如`concat`和`slice`，不能使用可变形方法，比如`push`和`splice`

> \*\*注意：\*\*只读数组不可变的特性能让代码更易于理解，不过其背后提供支持的任然是常规的Javascript数组。这就意味着，即便只是对数组做很小的改动，也要复制整个原数组。
>
> 对于小型数组来说，没什么影响，但是对于大型数组，可能会造成极大的影响。
>
> 如果打算大量使用不可变的数组，建议使用[immutable](https://www.npmjs.com/package/immutable)包

**使用并集数组的细节**

使用并集数组类型，我们一般有两种的声明方式，两种方式大体上一样，但是有一些细节上的区别

```typescript
// 可以是number数组，可以是string，也可以是number和string类型混合的数组
type ArrType1 = (number | string)[]; 
// 要么是number类型，要么是string类型
type ArrType2 = number[] | string[];

const arr1: ArrType1 = ["a", "b", "c"];
const arr2: ArrType2 = [1, 2, 3];
// const arr3: ArrType2 = [1, "a", 3]; // error
const arr4: ArrType1 = [1, "a", 3];
```

## 元组

**元祖类型是数组的子类型**，是定义数组的一种特殊方式。

长度固定，各索引位置上的值具有固定的已知类型。在某些固定的场合，使用元祖类型更加方便，严谨性也更好

**声明元组必须显式注解类型**，因为声明元组与数组的声明相同，都是使用方括号`[]`，因此默认推导出来的都是数组类型

比如，在Javascript中，我们经常使用数组来表示一个坐标点。这种做法在TS中也没有任何问题，但是如果我们使用元祖类型，那么无论是提示还是代码严谨性，就更加的好

```typescript
const pointer1: number[] = [10, 20];
const pointer2: [number, number] = [20, 30];
```

在typescript4.0中，甚至加入了`具名元祖`，让元祖类型的可读性更高

```typescript
const pointer3: [x:number, y:number] = [20, 30];
const user:[name:string, age:number, gender:"男"|"女"] = ["jack",20,"男"]
```

很明显，元祖结构进一步提升了**数组结构的严谨性**

不过元祖类型还是有一个问题，虽然名义上限定了有几个值，并且如果像下面这样写，会报错

```typescript
pointer3[2] = 40; // error 不能将类型40分配给类型undefined
```

但是却可以使用`push`方法往里面加入新的值

```typescript
pointer3.push(40);
console.log(pointer3)
```

因此，我们可以将元祖类型限制为可读`readonly`元祖

```typescript
const pointer3: readonly [x:number, y:number] = [20, 30];
```

## 方括号运算符`[]`

数组当然需要使用`[]`，在Javascript中我们经常使用`[]`来获取数组的值，或者动态引用获取对象属性的值

```typescript
const arr = ["a", "b", "c", "d", "e"];
console.log(arr[1]); // b

const a = "name";
const obj = {
  id: 1,
  name:'jack'
}
console.log(obj[a]);  // jack
```

在Typescript中，方括号运算符`[]`用于类型计算，取出对象类型的键对应的值的类型，比如`类型[键名]`，简写为`T[K]`会返回`T`类型的属性`K`的类型。

```typescript
type Person = {
  age: number;
  name: string;
  sex: boolean;
};

type Age = Person['age']; // number类型
```

方括号的参数如果是联合类型，那么返回的也是联合类型。

```typescript
type AgeOrName = Person['age'|'name']; // string | number
```

甚至可以获取数组的具体类型，注意下面的写法：

```typescript
const arr = ["a", "b", "c", "d", "e"];
type ArrType = typeof arr[number]; // string
```

因为在Javascript中，数组其实就是`key:value`的键值对，而数组的键也就是下标都是number类型

同样，如果是一个对象字面量类型的数组，一样会得到数组中对象字面量类型：

```typescript
type User = {
  name: string;
  age: number;
};

const users: User[] = [
  { name: "John", age: 25 },
  { name: "Steve", age: 30 },
  { name: "Mike", age: 35 },
];

type ArrType2 = typeof users[number]; // { name: string; age: number;}
```

如果是一个元组，就可以得到元组类型中所有位置上类型的联合类型：

```typescript
const roles: ["Admin", "User", "Guest"] = ["Admin", "User", "Guest"];
type ArrType3 = typeof roles[number]; // "Admin" | "User" | "Guest"
```

## 类型断言

类型断言（Type Assertion）可以用来手动指定一个值的类型。

在使用 `TypeScript` 的过程中，你可能会遇到这种情况：你比 `TypeScript` 更加清楚某个值的类型。 比如你从异步请求中拿到一个类型为`any`的值，但你清楚的知道这个值就是`string`类型，这个时候你可以通过**类型断言**方式告诉编译器：这就是一个string类型。类型断言有点类似于其他语言的类型转换，注意只是类似，它没有运行时的影响，**类型断言只是在编译阶段起作用**。

### 语法

```typescript
值 as 类型
或者
<类型>值 
```

```typescript
let someValue: any = "this is a string";
let strLength1: number = (<string>someValue).length;
// 如果要写断言，建议用as，因为上面的形式在react中会有歧义。尖括号语法与JSX的标签语法相冲突
let strLength2: number = (someValue as string).length;
```

注意在 `tsx` 语法中使用 `值 as 类型`。

### 用途

#### **联合类型断言：**

```typescript
type MyType = string | number | boolean;

function getLength(type: MyType) {
  console.log((type as string).length)
}

getLength("Hello World");

type Student = { name: string, score: number };
type Teacher = { name: string, age: number, subject: string };
type Person = Student | Teacher;

function print(person: Person) {
  console.log(person.name);
  console.log((person as Student).score)
}

print({ name: "John", score: 100});
```

其实从上面的代码中可以很明显的看出来，类型断言是有很明显的类型安全隐患的。所以我们一般在使用的时候，需要自己明确的知道确实可以进行断言，再进行操作。

#### 父类型断言为子类型

```typescript
class Animal { 
  eat() {
    console.log('animal eat')
  }
}

class Dog extends Animal {
  eat() {
    console.log('dog eat')
  }
  bark() {
    console.log('dog bark')
  }
}

class Cat extends Animal {
  eat() {
    console.log('cat eat')
  }
  meow() {
    console.log('cat meow')
  }
}

function feed(animal: Animal) {
  (animal as Cat).meow();
}
```

还记得我们之前的`instanceof`吗？

```typescript
class Animal { 
  eat() {
    console.log('animal eat')
  }
}

class Dog extends Animal {
  eat() {
    console.log('dog eat')
  }
  bark() {
    console.log('dog bark')
  }
}

class Cat extends Animal {
  eat() {
    console.log('cat eat')
  }
  meow() {
    console.log('cat meow')
  }
}

function feedAnimal(animal: Animal) {
  if (animal instanceof Dog) {
    animal.bark(); // Dog
  }
  else if (animal instanceof Cat) {
    animal.meow(); // Cat
  }
  else {
    animal.eat(); // Animal
  }
}
```

其实类型安全的做法就是应该使用类型守卫，但是有时候可能使用起来不那么方便，或者说其实类型我们很确定，那就可以直接使用类型推断，比如常见的DOM事件操作

```typescript
const inputDom = document.querySelector("input");
inputDom!.addEventListener("change", e => { 
  console.log((e.target as HTMLInputElement).value);
})
```

#### 将任何一个类型断言为 `any`

(某些情况下可以被断言为`unknown`)

有时候，当我们引用一个在此类型上不存在的属性或方法时，就会报错：

```ts
const obj = {
  name: 'jack',
  age: 18
}
console.log(obj.sex) // 类型“{ name: string; age: number; }”上不存在属性“sex”
```

对象`obj`上没有`sex`这样的一个属性，当然TS就会提示错误。

但有的时候，我们非常确定这段代码不会出错，比如：

```ts
window.foo = 1; // 类型“Window & typeof globalThis”上不存在属性“foo”
```

往全局对象`window`上添加新的属性，这可能是我们经常会做的操作，但是`window`对象类型上没有我们`foo`这个属性，当然同样也会报错。

此时我们可以使用 `as any` 临时将 `window` 断言为 `any` 类型：

```typescript
(window as any).foo = 1;
```

> 当然，上面的这个例子我们也可以通过扩展 `Window` 的类型来解决这个问题:
>
> ```typescript
> export {}
> declare global { 
> interface Window {
>  foo: number;
> }
> }
>
> window.foo = 1;
> ```
>
> 不过如果只是临时的增加 `foo` 属性，`as any` 会更加方便。
>
> 我的意思是，我们不能滥用 `as any`，但是也不要完全否定它的作用，我们需要在**类型的严格性和开发的便利性之间掌握平衡**。才能发挥出 TypeScript 最大的价值。

#### 将 `any/unknown` 断言为一个具体的类型

在日常的开发中，我们不可避免的需要处理 `any` 或者`unknown`类型的变量，它们可能是由于第三方库未能定义好自己的类型，也有可能是历史遗留问题，还可能是受到 TypeScript 类型系统的限制而无法精确定义类型的场景。

遇到 `any` 或者`unknown`类型的变量时，我们可以通过类型断言把 `any` 或者`unknown`断言为精确的类型。

```typescript
// 第三方API或者历史遗留函数
function getData(id: number): any {
  // 模拟：根据id获取的对象数据
  // ......
  return {id:1, name: 'jack', age: 18};
}

interface User{
  id: number;
  name: string;
  age: number;
}

const user = (getData(1) as User)
console.log(user.name)
```

### 限制

并不是任何一个类型都可以被断言为任何另一个类型。

```typescript
let str = "123";
let n = str as number; // error
```

两个完全没有关联的类型进行断言，这当然会报错，相信大家也能想的通，因此，什么情况下能断言，就很好理解了。

具体来说，若 `A` 兼容 `B`，那么 `A` 能够被断言为 `B`，`B` 也能被断言为 `A`。

```typescript
let str1:"hello" = "hello";
let str2 = "hello";
str2 = str1; // 可以直接赋值
// str2 = str1 as string; 
str1 = str2 as "hello"; // 可以使用类型断言
```

对象类型也一样

```typescript
let a: Animal = new Animal();
let b: Dog = new Dog();

// a = b; // 可以直接赋值
b = a as Dog; // 可以使用类型断言, 但是不安全Animal没有bark方法
b.eat();
// b.bark(); // error
```

### 非空断言

当你确信某个值不是`null`或`undefined`时，可以使用非空断言

**语法:** `值!`，比如`someValue!`

```typescript
let maybeString: string | null = "hello";
let definitelyString = maybeString!;
```

```typescript
function getRandom(length?: number) { 
  if (!length) {
    return undefined;
  }
  
  return Math.random().toString(36).slice(-length);
}
let s = getRandom(6);
// 可以使用类型断言
(s as string).charAt(0);
// 由于就是字符串和非空的处理，可以使用非空断言
s!.charAt(0);
```

```typescript
type Box = {
  id: number
  name: string
}

function getBox(): Box | undefined {
  if (Math.random() > 0.5) {
    return {
      id: 1,
      name: "box1",
    }
  }
  return undefined;
}

function createProduction(box:Box) { 
  // todos...
}

createProduction(getBox() as Box);
// 非空断言
createProduction(getBox()!);
```

### 双重断言

既然：

*   任何类型都可以被断言为 `any`(某些情况下可以被断言为`unknown`)
*   `any`或`unknown`可以被断言为任何类型

那么就可以使用双重断言 `as any as 类型` 来将任何一个类型断言为任何另一个类型

```typescript
let str = "123Hello";
let n = str as unknown as number; 
console.log(typeof n);
```

这样写很明显有类型安全的问题，类型断言并不等于类型转换，编译之后是没有类型的，所以通过tsc编译之后你会发现，其实就是把变量`str`赋值给了变量`n`

```typescript
let str = "123Hello";
let n = str;
console.log(typeof n); // string
```

### as const断言

**`as const`断言** 用于指示 TypeScript 将一个变量视为常量，并据此推断出最具体的类型。并且，使用 `as const` 时，TypeScript 会将**数组视为只读元组**，**对象的属性也会被视为只读属性**，且对象或数组中的值会被推断为字面量类型，而不是更一般的类型（如 `string`、`number` 等）

```typescript
// a 的类型是 'Hello'
let a = 'Hello' as const;

// arr 的类型是 readonly [1, 2, 3]
let arr = [1, 2, 3] as const;

// obj 的类型是 { readonly x: 10; readonly y: 20; }
let obj = { x: 10, y: 20 } as const;

// 对于更复杂的嵌套一样起作用
const user = {
  id:1,
  name:"jack",
  address:{
    city:"成都",
    province:"四川"
  }
} as const

/*
user的类型是: {
    readonly id: 1;
    readonly name: "jack";
    readonly address: {
        readonly city: "成都";
        readonly province: "四川";
    };
}
*/
```

as const结合着方括号运算符，有时候可以非常方便的处理一些看起来比较复杂的问题。

比如，需要将数组中的内容转换为联合类型

```typescript
const roles = ["角色列表", "用户删除", "用户查询", "权限详情"] as const
type Role = typeof roles[number]; //"角色列表" | "用户删除" | "用户查询" | "权限详情"
```

## satisfies

`satisfies`是一个类型操作符，它是`TS4.9`的新功能。和类型断言`as`功能比较类似，但是比类型断言更加安全也更加智能，因为他能在满足类型安全的前提下，自动帮我们做类型收窄和类型提示。

```typescript
interface IConfig {
  a: string | number
}

// Error   类型 "{}" 中缺少属性 "a"，但类型 "IConfig" 中需要该属性。
const legacy: IConfig = {}
// 但是使用legacy.a竟然不会报错
console.log(legacy.a)

// 这样做并不安全，因为{}中并没有属性a
const legacyAs = {} as IConfig
// 直接调用竟然也不会报错
console.log(legacyAs.a)

// Error 类型 "{}" 中缺少属性 "a"，但类型 "IConfig" 中需要该属性。
const current = {} satisfies IConfig
// 调用也会报错
console.log(current.a)

//const currentWithValue:IConfig = { a: 2 } 
//currentWithValue.a.toFixed() //error 类型string|number上不存在属性toFixed

//const currentWithValue = { a: 2 } as IConfig
//currentWithValue.a.toFixed() //error 类型string|number上不存在属性toFixed

const currentWithValue = { a: 2 } satisfies IConfig
// 此时使用 a 的时候会自动推断我们声明的类型,不再是联合类型
// satisfies关键字可以帮助我们反向推导
currentWithValue.a.toFixed() 
```

再比如在某些映射类型中：

```typescript
type MyElement = {
  tagName: string;
  src: string;
  [key: string]: any;
};

const element:MyElement = {
  tagName: "img",
  src: "https://example.com/image.png",
  alt: "Example Image"
};

console.log(element.alt) // 没有类型提示
```

可以使用`satisfies`

```typescript
const element = {
  tagName: "img",
  src: "https://example.com/image.png",
  alt: "Example Image"
} satisfies MyElement;

console.log(element.alt)
```

## 枚举

### 为什么使用枚举？

在讲解具体使用枚举之前，首先要理解为什么要使用枚举

其实枚举在其他语言中它都是老朋友了，比如`java`，`c#`。

比如我们现在要定义春夏秋冬，颜色，月份，星期，方向等等有序列或者比较固定离散值（可以被清晰区分并计数的值）的情况，在javascript中，我们会想到用const定义一系列常量，在Typescript我们会想到用字面量的联合类型来处理

```typescript
type Gender = "男" | "女";
type Color = "red" | "blue" | "green";
type Direction = "up" | "down" | "left" | "right";
type Status = "success" | "error" | "warning";
type Weekday = "Sun" | "Mon" | "Tue" | "Wed" | "Thu" | "Fri" | "Sat" ;

function fn1(color: Color) { 
  switch (color) { 
    case "red":
      console.log(color);
      // todo...
      break;
    case "blue":
      console.log(color);
      // todo...
      break;
    case "green":
      console.log(color);
      // todo...
      break;
  }
}
```

但是这么写，其实也会遇到`java`，`c#`语言在处理上的一些问题，也就是**逻辑含义和真实的值产生了混淆，会导致当修改真实值的时候，产生大量的修改**

简单来说，就是上面的`"red" | "blue" | "green"`颜色如果想要修改为其他的颜色，比如中文的`"红"|"蓝"|"绿"`，不单单声明要改，整个判断也需要修改。所以无论是像`java`，`c#`这样的类型语言，或者是像Typescript才有了枚举这样的类型。

Typescript声明枚举非常简单

```typescript
enum Color {
  Red,
  Blue,
  Green
}

function fn2(color: Color) { 
  switch (color) { 
    case Color.Red:
      console.log(color);
      break;
    case Color.Blue:
      console.log(color);
      break;
    case Color.Green:
      console.log(color);
      break;
  }
}
fn2(Color.Red);
```

> 按约定，枚举名称最好为首字母大写的单数形式。枚举中的键也为首字母大写

Typescript枚举大体分为两种：字符串到字符串之间的映射，字符串到数字之间的映射。

Typescript可以自动为枚举中的各个成员推导对应的数字。默认从0开始，依次往下，你也可以自己手动设置

```typescript
enum Color {
  Red = 0,
  Blue = 1,
  Green = 2
}
```

甚至如果手动设置一个开头，Typescript会自动的往下为你推导下一个枚举对应的数值

```typescript
enum Color {
  Red = 100,
  Blue, //101
  Green = 100 + 200, //甚至可以得到计算之后的值
  Yellow, //301
}
```

当然也可以定义字符串到字符串的映射

```typescript
enum Color {
  Red = 'red',
  Blue = 'blue',
  Green = '#008000',
  Yellow = '#FFFF00'
}
```

当然，前面为什么说大体分为两种，因为其实还可以数值和字符串混合，这种一般称为**异构枚举**，不过这种就不推荐了

```typescript
enum Color {
  Red = 100,
  Blue = "blue",
  Green = 100 + 200,
  Yellow = "yellow"
}
```

再来一个例子，大家理解一下上面这句话的意思

写一个函数处理参数传递的各种不同的状态，比如`"success","notfound","error"`

```typescript
type StatusType = "success" | "notfound" | "error";

function checkStatus(status: StatusType) { 
  if (status === "success") {
    console.log(status);
    // todo...
  }
  else if (status === "notfound") {
    console.log(status);
    // todo...
  }
  else if (status === "error") {
    console.log(status);
    // todo...
  }
}
```

上面的代码虽然通过类型字面量的联合类型进行了判断，但是某一天要修改类型了，改成中文 `"成功"|"未找到"|"失败"`，或者直接改成数字，`200 | 404 | 500`，那么下面所有的判断都需要改。但是如果一开始就使用的是枚举，事情就简单了。就算要修改，把枚举对应的值，修改了就行了。

```typescript
enum Status { 
  Success = 200,
  NotFound = 404,
  Error = 500
}

function checkStatus(status: Status) { 
  if (status === Status.Success) {
    console.log(status);
    // todo...
  }
  else if (status === Status.NotFound) {
    console.log(status);
    // todo...
  }
  else if (status === Status.Error) {
    console.log(status);
    // todo...
  }
}
```

### 双向映射

枚举和对象的差异还在于，**对象是单向映射的**，我们只能从键映射到键值。而**枚举是双向映射的**，即你可以从枚举成员映射到枚举值，也可以从枚举值映射到枚举成员：

```typescript
enum Direction { 
  Up,
  Down,
  Left,
  Right
}
const upValue = Direction.Up;
console.log(upValue) // 0
const upKey = Direction[0];
console.log(upKey) // Up
```

为什么可以这样，我们看一下编译后的产物就知道了

```javascript
var Direction;
(function (Direction) {
    Direction[Direction["Up"] = 0] = "Up";
    Direction[Direction["Down"] = 1] = "Down";
    Direction[Direction["Left"] = 2] = "Left";
    Direction[Direction["Right"] = 3] = "Right";
})(Direction || (Direction = {}));
const upValue = Direction.Up;
console.log(upValue); // 0
const upKey = Direction[0];
console.log(upKey); // Up
```

`obj[k] = v` 的返回值即是 v，因此这里的 `obj[obj[k] = v] = k` 本质上就是进行了 `obj[k] = v` 与 `obj[v] = k` 这样两次赋值。

但需要注意的是，仅有值为数字的枚举成员才能够进行这样的双向枚举，**字符串枚举成员仍然只会进行单次映射**：

```typescript
enum Direction { 
  Up = 0,
  Down = 1,
  Left = "left",
  Right = "right"
}
```

**编译之后**

```javascript
var Direction;
(function (Direction) {
    Direction[Direction["Up"] = 0] = "Up";
    Direction[Direction["Down"] = 1] = "Down";
    Direction["Left"] = "left";
    Direction["Right"] = "right";
})(Direction || (Direction = {}));
```

> 通过上面的代码，大家有没有发现，**枚举类型相当的特殊，既作为类型，也可以是值**。

### 枚举的一些问题

> 在Javascript中，是没有enum枚举类型的，虽然有相关的[enum提案](https://github.com/rbuckton/proposal-enum)，不过一直没有进展。所以对于枚举来说，实际上是有一些小坑在里面的。

比如，从上面的编译结果可以看出，枚举类型在实际运行环境中编译成了一个**立即执行函数（IIFE）**。如果是普通业务，这不是什么问题。但如果这是一个 ts 写 npm 第三方库，需要提供给别人调用，就会发现因为枚举类型变成了立即执行函数（`IIFE`），无法被 `tree shaking` 优化掉，因为这个 `IIFE` 有副作用。

当然了，一般枚举的内容也不会太多，其实影响有限，但是这确确实实是枚举存在的一个问题，特别是现在特别鼓吹ESM浏览器模块化的今天，这个问题可能会被放大。

还有一个问题是，由于**枚举是双向映射的**，那么，下面的代码注意观察

```typescript
enum Direction { 
  Up = 0,
  Down = 1,
  Left = 2,
  Right = 3
}
console.log(Direction[0]) // Up
console.log(Direction[99]) // 不报错，undefined
```

`Direction[99]`这样的写法，在Typescript中竟然没有报错...或者这样写

```typescript
const n: number = 11;
const dir: Direction = n;
```

这样写，竟然也不会报错，当然这样写是能够理解的，因为我们有时候会使用枚举实现一些更加灵活的场景处理，比如下面的代码

```typescript
enum AttackType {
  // Decimal    // Binary
  None = 0,     // 0000
  Melee = 1,    // 0001
  Fire = 2,     // 0010
  Ice = 4,      // 0100
  Poison = 8,   // 1000
}

// 一个攻击，位运算：属性 近战 | 火 | 毒
const MeleeAndFireAndPoison = AttackType.Melee | AttackType.Fire | AttackType.Poison

const attack = (attack: AttackType) => {console.log(attack)}
// 这里 `MeleeAndFireAndPoison` 可以分配给类型`AttackType`
// 但是不能直接传入字面量类型的数值11
attack(MeleeAndFireAndPoison)
// 直接传入AttackType.Melee，也可以传入枚举对应的0,1,2,4,8
attack(AttackType.Melee)
```

### 常量枚举

如果希望屏蔽不安全的访问操作，可以使用**常量枚举**

```typescript
const enum Direction { 
  Up = 0,
  Down = 1,
  Left = 2,
  Right = 3
}

// console.log(Direction[0]) // error 不能反向查找
console.log(Direction.Up) // 0
```

1.  常量枚举不允许反向查找
2.  常量枚举默认并不会生产任何Javascript代码，而是在用到枚举成员的时候直接插入对应的值

```typescript
console.log(0 /* Direction.Up */); // 0
```

上面的常量枚举代码，编译之后就只有这么一句

### isolatedModules

如果在工程中使用枚举类型，务必要设置tsconfig的属性`isolatedModules:true`，因为有些打包工具并没有依赖Typescript的`tsc`进行类型检查和类型转译，像 `esbuild` 和 `Babel`这样的工具会单独编译每个文件，因此它们无法判断导入的名称是类型还是值。所以有一些Typescript的特性是容易产生错误的，比如`const enum`。这个内容在[vite](https://cn.vitejs.dev/guide/features.html#isolatedmodules)和[esbuild](https://esbuild.github.io/content-types/#isolated-modules)中都有相关的说明

# 函数与泛型

## 函数声明与调用

函数我们之前一直在使用了，基本上和Javascript声明函数是一样的，只是在Typescript中我们需要现实的注解函数的参数

```typescript
function add(a: number, b: number): number{
  return a + b;
}
```

函数的返回类型Typescript可以自己推导出来，不过也可以显示的注解

当然对于函数的声明也和Javascript一样，无论是具名函数，还是函数表达式，还是箭头函数，都没有任何问题

```typescript
function sayHello1(name:string) {
    return "hello " + name;
}

const sayHello2 = function (name: string) { 
    return "hello " + name;
}

const sayHello3 = (name: string): string => { 
  return "hello " + name;
}

const sayHello4 = (name: string) => "hello " + name

const sayHello5 = (name: string) => {
  if (name === "admin") { 
      return "hello admin"
  }
  return;
}
```

在函数调用的时候，我们就无需提供任何额外的类型信息了，直接传入实参即可，Typescript将检查实参是否与函数的形参类型兼容

```typescript
const sum = add(1, 2);
```

返回的结果也不需要你纠结，类型是固定的。

如果忘记传入某个参数，或者传入的参数类型有误，Typescript将指出问题

```typescript
const sum = add(1); //error 应有2个参数，但获得1个
const str = sayHello1(123); // error 类型“123”的参数不能赋给类型“string”的参数

```

### 可选参数与默认参数

同样可以使用可选符号`?`把参数标记为可选。

> 声明函数的参数时，必要的参数放在前面，然后才是可选参数

```typescript
function sendMessage(userId: number, message?: string) { 
  console.log(userId, message || "");
}
sendMessage(1);
```

与在Javascript中一样，可以为可选参数提供默认值，这样做在语义上与把参数标记为可选是一样的。

> 带默认值的参数调用时可以不用传入参数的值，并且带默认值的参数不要求一定要放在参数列表的末尾，可选参数是必须放在末尾。不过默认参数放在前面也没有任何意义，约定俗成我们都还是放在末尾。

```typescript
function sendMessage(userId: number, message="hello") { 
  console.log(userId, message || "");
}
```

### 剩余参数

函数有时候接受参数的数量是不定的，如果不想让参数固定，在以前，我们可以使用arguments这个隐藏参数搞定

```typescript
function sum() { 
  return Array.from(arguments).reduce((result, item) => result + item, 0);
}
sum(1, 2, 3, 4, 5); //error
```

使用arguments的坏处显而易见，就算我们之前写Javascript，你也不会使用arguments去处理这些问题。在Typescript更加如此。

1.  arguments是一个伪数组，使用的时候还需要转换才能使用数组相关方法
2.  在调用的时候，会明确的提醒你，这个函数不需要参数，但是你却给了参数
3.  还有一个隐藏的点是，reduce函数调用的回调函数中，所有的参数全是any

要确保安全可靠，我们当然应该使用**剩余参数(rest parameter)**

```typescript
function sum(...numbers:number[]) { 
  return numbers.reduce((result, item) => result + item, 0);
}
sum(1, 2, 3, 4, 5);
```

使用剩余参数，上面所有的问题都解决了：

1.  剩余参数是一个数组，并且我们可以使用Typescript定义具体的类型
2.  调用函数的时候，也会有明确的提示
3.  reduce回调函数中的参数全部都有具体的类型

当然，唯一需要注意一点是:

> 一个函数最多只能有一个剩余参数，而且必须位于参数列表的最后

### this的类型注解

在Javascript中，我们可能会写出下面的代码（可以在浏览器上测试）

```typescript
function showDate() { 
  return `${this.getFullYear()}-${this.getMonth() + 1}-${this.getDate()}`
}
```

这个函数里面的`this`，其实很明显是为了获取`Date`对象，所以，我们调用的时候，会使用`call`方法绑定具体的Date对象

```typescript
function showDate() { 
  return `${this.getFullYear()}-${this.getMonth() + 1}-${this.getDate()}`
}
showDate.call(new Date);
```

> 如果打开了`"strict":true`，默认也会开启`"noImplicitThis": true`，没有显示的指定this的类型也会提示错误，在一般的函数中，如果要使用`this`，就必须显示的标注`this`的类型
>
> **注意**：`noImplicitThis`不强制要求类和对象的函数必须要注解`this`

当然，这种写法本身就是很危险的，谁也不知道这个`showDate`方法应该如何去调用，不过，在`Typescript`中如果出现了这种写法，我们可以使用`this`的类型注解，确保需要传入对应的this对象

```typescript
function showDate(this: Date) { 
  return `${this.getFullYear()}-${this.getMonth() + 1}-${this.getDate()}`
}
// showDate(); //error
showDate.call(new Date()); 
// showDate.call(null); // 如果"strictBindCallApply":false不会报错
```

> 如果函数使用`this`，可以在函数的第一个参数中声明`this`类型(放在其他参数之前)，这样在调用函数的时候，Typescript将确保`this`是你预期的类型
>
> `this`不是常规的参数，而是保留字，是函数签名的一部分

> `"strictBindCallApply": true` 开启这个配置选项能比较安全的调用`.call`、`.apply`和`.bind`，会检查传入的参数是否和`this`匹配，当然`strictBindCallApply`配置也是属于`strict`家族的一员

## 调用签名

我们现在在讲函数，那么我们声明的函数到底是什么类型呢？就是一个`Function`类型吗？

其实，和我们之前讲的对象类型一样，object能描述所有对象，function也可以描述所有函数，但是并不能体现函数的具体类型

```typescript
function add(a: number, b: number) { 
  return a + b;
}
```

像上面这样的函数，我们可以用Typescript进行描述

```typescript
(a: number, b: number) => number
```

这是Typescript表示函数类型的句法，也称为**调用签名**。

> 函数的调用签名只包含类型层面的代码，即只有类型，没有值。因此，函数的调用签名可以表示参数的类型、this的类型、返回值的类型。剩余参数的类型和可选参数的类型，但是无法表示默认值（因为默认值是值，不是类型）。调用签名没有函数体，无法推导出返回类型，所以必须显式的注解
>
> 函数签名其实对我们写函数也有指导意义。

```typescript
type Greet = (name: string) => string;
function greet(name: string) { return name }

type Log = (userId: number, message?: string) => void;
function log(userId: number, message="hello") {}

type SumFn = (...numbers: number[]) => number;
function sumFn(...numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0);
}
```

我们可以把调用签名和函数表达式结合起来

```typescript
type Log = (userId: number, message?: string) => void;
const log: Log = (userId, message) => {
  console.log(userId, message);
}
```

将函数表达式注解为Log类型后，你会发现，不必再此注解参数的类型，因为在定义Log类型的时候已经注解了message和userId的类型。Typescript能从Log中推导出来，同理，返回值类型其实也是一样（当然返回值类型本身就能帮我们进行推导）

上面使用的都是类型别名，当然也能使用`interface`

```typescript
interface Log {
  (userId: number, message?: string): void;
}

// type Log = (userId: number, message?: string) => void;
const log: Log = (userId, message) => {
  console.log(userId, message);
}
```

其实，如果我们已经有具体的函数了，完全可以通过`typeof`获取函数的类型声明

```typescript
function greet(name: string) { return name }

function log(message: string, userId="xxx1") {}

function sumFn(...numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0);
}

type Greet = typeof greet;
type Log = typeof log;
type SumFn = typeof sumFn;
```

如果是有回调函数，一样添加回调函数相关声明就行了

```typescript
function handleData(data: string, callback:(err: Error | null, result: string) => void):void {
  // 模拟一些操作
  if (data === "error") {
    callback(new Error("An error occurred"), "");
  } else {
    callback(null, `Processed data: ${data}`);
  }
}
```

当然可以把`callback`的声明再提取成一个类型别名

```typescript
// 注意：没有用模块化，类型别名的命名容易和全局变量冲突, 比如ErrorCallback
type ErrorCB = (err: Error | null, result: string) => void;

function handleData(data: string, callback:ErrorCB):void {
  ......
}
```

当然也能够整个函数提取为类型别名或者接口，交给函数表达式处理：

```typescript
type ErrorCB = (err: Error | null, result: string) => void;

type HandleData = (data: string, callback: ErrorCB) => void;

const handleData: HandleData = (data, callback) => { 
  // 模拟一些操作
  if (data === "error") {
    callback(new Error("An error occurred"), "");
  } else {
    callback(null, `Processed data: ${data}`);
  }
}
```

当然了，也能使用typeof直接获取已有函数的类型声明：

```typescript
type HandleData = typeof handleData;
```

在对象字面量类型中声明函数类型，和普通的函数类型声明没有什么差别：

```typescript
type User = {
  name: string;
  id: number;
  show: (name: string) => void;
  info(id: number): string;
}
```

## 上下文类型推导

直接把函数类型进行声明，Typescript能从上下文中推导出参数的类型。这是Typescript类型推导的一个强大特性，我们一般称为**上下文类型推导**。

**上下文类型推导，在某些时候非常的有用，比如回调函数中**

```typescript
function times(fn: (index: number) => void, n: number) { 
  for (let i = 0; i < n; i++) { 
    fn(i);
  }
}

times((n:number) => console.log(n), 4);
```

上面的函数times的回调函数fn，强调需要一个number类型的参数，并且没有返回类型。

当我在调用times函数的时候，当然需要传入这个一个回调函数`(n:number) => console.log(n)`

按照正常情况，既然是一个函数，那么函数中传递的参数，就应该声明类型。

但是，这里其实我们可以省略，直接简写为:

```typescript
times(n => console.log(n), 4);
```

因为Typescript能从上下文推导出n是一个数字，因为在times的签名中，我们声明回调函数f的参数index是一个数字。那么Typescript就能推导出，下面传入的回调函数中的参数n，就是那个参数，该参数的类型必然应该是number类型

但是，也有需要注意的地方：

> 如果回调函数的声明不是在行内直接声明，那么Typescript无法推导出它的类型

```typescript
const fn = (n) => console.log(n); // error 参数n隐式具有“any”类型
times(fn, 4);
```

这个错误当然也很好理解，外部直接声明的fn相当于是一个全新的函数了，在声明的时候和times函数是没有任何关联的，当然不可能进行上下文类型推导

## 重载

在某些逻辑较复杂的情况下，函数可能有多组入参类型和返回值类型.

比如有这样简单的需求：函数有两个参数，要求两个参数如果都是number类型，那么就做乘法操作，返回计算结果，如果两个参数都是字符串，就做字符串拼接，并返回字符串拼接结果。其他情况直接抛出异常：参数类型必须相同

> 首先，**很多初学者的直观想法是，我直接声明两个不同的函数不就完了**。
>
> 首先这种做法不是我们要讲的这个概念。另外，其实我们做的事情是一样的，比如`console.log()`函数，我们可以传递number，string，boolean甚至对象，都能实现打印，但是使用用到的都是一个`console.log()`函数，如果不同的参数，对应不同的函数名，那这样对于使用者来说，是极大的心智负担。

根据这样的做法，我们很容易写出下面的代码：

```typescript
function combine(a: number | string, b: number | string){ 
  if (typeof a === "number" && typeof b === "number") { 
    return a * b;
  } else if (typeof a === "string" && typeof b === "string") { 
    return a + b;
  }
  throw new Error("must be of the same type");
}

const result = combine(2, 3);
```

**这个代码，咋看没有任何问题，但实际上隐含了很多问题在里面。**

**第一个，这样的代码实际并没有起到类型约束的效果**，我们要类型系统，目的就是要在编译期间就帮我们提示错误，避免运行时错误，然后再回来调试。而现在这个代码的问题：

1.  参数可以输`number`也可以输入`string`，并没有在编译时就给我提示不能输入不同类型的参数
2.  返回值类型并不固定，两个参数是`number`，那么返回的类型，就应该一定是`number`，但是现在返回的是`string | number`

**第二个，是类型编程语言的常识问题**：在很多静态语言中，一旦指定了特定的参数和返回类型，就只能使用相应的参数调用函数，而且返回值的类型始终如一。而我们已经习惯了Javascript的写法，了解了一点点Typescript语法，就觉得上面应该是没问题的啊，有类型的限定，有函数的自动推导。

其实，在很多静态语言中，上面的写法根本不成立，要么参数指定是数值类型，要么参数固定是字符串类型，也没有所谓的推导，函数返回值类型也必须指定，比如**下面的伪代码**：

```typescript
function combine(a:number, b:number):number{
	return a * b
}
function combine(a:string, b:string):string{
	return a + b
}
```

声明函数的时候就固定好，这样省去了判断的麻烦。

所以，简单来说，其实Typescript对比其他静态编程语言，还是具有一定的动态性，函数的输出类型取决于输入类型的推导。你可以把这个理解为Typescript是更先进的类型系统...也可以理解为是为了兼容Javascript的动态性不得已而为之。

基于这个问题，我们可以使用\*\*函数重载签名（Overload Signature）\*\*来解决这个问题

```typescript
function combine(a: number, b: number): number;
function combine(a: string, b: string): string;
function combine(a: number | string, b: number | string){ 
  if (typeof a === "number" && typeof b === "number") { 
    return a * b;
  } else if (typeof a === "string" && typeof b === "string") { 
    return a + b;
  }
  throw new Error("must be of the same type");
}

const result = combine(2, 3);
```

这里我们的三个 `function combine` 其实具有不同的意义：

*   `function combine(a: number, b: number): number;`，**重载签名一**，传入 a和b 的值为 number 时，函数返回值类型为 number 。
*   `function combine(a: string, b: string): string;`，**重载签名二**，传入 a和b 的值为 string 时，函数返回值类型为 string 。
*   `function combine(a: number | string, b: number | string)`，**函数的实现签名**，会包含重载签名的所有可能情况

> 注意：重载签名和实现签名必须放在一起，中间不能插入其他的内容

继续看下面的例子，根据函数传递的参数，如果传入`string`类型，就转换为10进制的`number`类型，如果传入的是`number`类型或者其他类型，就调用`toString()`转换为`string`类型

```typescript
function changeType(x: string | number): number | string { 
  return typeof x === 'string' ? parseInt(x, 10) : x.toString();
}
changeType("1")
```

这样写代码依然和之前的问题一样，不能在编译时提供帮助，因此加上**重载签名**

```typescript
function changeType(x: string): number;
function changeType(x: number): string;
function changeType(x: string | number): number | string { 
  return typeof x === 'string' ? parseInt(x, 10) : x.toString();
}
changeType("2")
```

不过在声明重载的时候，还是有一些细节需要注意，比如，我们模拟`DOM API`中`createElement`函数的处理，这个函数大家都用过，参数传递具体的标签名字符串，就帮我们创建对应的HTML元素

```typescript
function createElement(tag: "a"): HTMLAnchorElement;
function createElement(tag: "canvas"): HTMLCanvasElement;
function createElement(tag: "table"): HTMLTableElement;
function createElement(tag: string): HTMLElement {
  return document.createElement(tag);
}

const a = createElement("a"); // ok
const b = createElement("b"); // error
```

由于重载签名只有`a | canvas | table`的情况，因此，如果调用函数的时候，传入不是这三个类型的字符串就会报错，其实我们可以**再加入一个兜底的重载签名**，如果用户传入自定义标签名，或者一些前沿性的标签名，我们直接返回一般性的`HTMLElement`

```diff
function createElement(tag: "a"): HTMLAnchorElement;
function createElement(tag: "canvas"): HTMLCanvasElement;
function createElement(tag: "table"): HTMLTableElement;
+function createElement(tag: string): HTMLElement;
function createElement(tag: string): HTMLElement {
  return document.createElement(tag);
}

const a = createElement("a");
```

需要注意的是：**拥有多个重载声明的函数在被调用时，是按照重载的声明顺序往下查找的**，简单来说，特殊的子类型，比如类型字面量等我们放在上面，**兜底的类型，我们应该放在最后**，如果你讲兜底的类型放在的最上面，无论如果，函数签名找到的都是第一个

> 实际上，`TypeScript` 中的重载是**伪重载**，它只有**一个具体实现**，其**重载体现在方法调用的签名上而非具体实现上**。而在如 `Java` 等语言中，**重载体现在多个名称一致但入参不同的函数实现上**，这才是**更广义上的函数重载**。

## 理解泛型

前面讲解了这么多，突然有一天有一个很简单的需求摆在你的面前，让你用Typescript封装一个函数，传入任意类型的参数，传入什么类型就返回什么类型......

对于Javascript来说，这有什么难度？甚至用箭头函数写更加简单

```javascript
function identity(value){
  return value;
}
const identity = value => value;
```

但是对于Typescript来说，就有问题了，参数要有约束，返回的类型也应该和参数是同一个类型，那这该怎么办？

难道传入`number`？传入`string`？

```typescript
function identity(value:number){
  return value;
}
```

但是这样不是限定死了，就只能是参数限定的类型吗？

既然要任何类型，首先你会想到用`any`

```typescript
function identity(value:any){
  return value;
}

const s = identity("hello");
```

但是用了`any`和直接写Javascript有什么区别呢？这就丧失了类型检查的效果。就算现在不报错了，**最后得到的变量其实也不知道到底是什么类型**，比如上面代码中的变量，并没有调用字符串的相关方法的提示。这就完全丧失了使用Typescript的意义。

当然这个时候，我们就会想到前面刚刚讲的**函数重载**

```typescript
function identity(value: number):number;
function identity(value: string):string;
function identity(value: boolean):boolean;
function identity(value: number | string | boolean): number | string | boolean { 
  return value;
}

const s = identity("aaa");
```

这么写貌似没问题了，但是仅仅就只有3个基本类型啊，如果还有不同类型的数组呢？不同类型的数组都还好说，无非就继续往上加类型而已

```typescript
function identity(value: number):number;
function identity(value: string):string;
function identity(value: boolean): boolean;
function identity(value: number[]): number[];
function identity(value: string[]):string[];
function identity(value: number | string | boolean | number[] | string[]): number | string | boolean | number[] | string[]{ 
  return value;
}

const s1 = identity([1,2,3,4]);
const s2 = identity(["a","b","c","d"]);
```

但是如果还有对象类型呢？

```diff
function identity(value: number):number;
function identity(value: string):string;
function identity(value: boolean): boolean;
function identity(value: number[]): number[];
function identity(value: string[]): string[];
+function identity(value: object): object;
+function identity(value: number | string | boolean | number[] | string[] | object): number | string | boolean | number[] | string[] | object{ 
+  return value;
+}

const s1 = identity([1,2,3,4]);
const s2 = identity(["a","b","c","d"]);
+const s3 = identity({ id: 1, name: "aaa" });
+console.log(s3.name) // error 类型“object”上不存在属性“name”
```

对象类型object会报错，为什么？这在我们之前就解释过，object仅仅表示对象而已，并不知道对象里面具体有什么，那我们就只能使用对象字面量...那这就完全没戏了。谁知道对象字面量里面有多少的内容呢?

那么这里好像就没有更好的办法可以解决了？

如果能利用Typescript的自动推导的功能，**我不确定当前用什么类型，当用到什么类型的参数的时候，根据我传给你的类型进行推导，只要在我代码用到了推导的类型，那么就都是这个类型**，这就是我们要讲的泛型

```typescript
function identity<T>(value: T): T{ 
  return value;
}
```

在函数名后，使用尖括号`<>`来声明泛型`T`，表示传递的泛型的类型，你可以把他先理解为一种占位符号。后面凡是出现一样的这个符号`T`，那就表示是一样的类型。

本质上`T`其实和我们写的number，string等等是一个意思。当我们调用时：

```typescript
function identity<T>(value: T): T{ 
  return value;
}

type User = {
  id: number,
  name: string
}

const s1 = identity<number>(1)
const s2 = identity<string>("a")
const s3 = identity<User>({id:1,name:"aaa"})
console.log(s3.name) // ok
```

当我们调用的时候，TS其实可以根据我们传入的参数自动推导泛型的类型，所以，调用的时候，前面的`<>`是可以省略的。

```typescript
const s1 = identity(1)
const s2 = identity("a")
const s3 = identity({id:1,name:"aaa"})
console.log(s3.name) // ok
```

那为什么是`T`？

> `T`就是一个类型名称，如果愿意，可以使用任意的其他字母名称，例如，A，B，C等等。
>
> 按照惯例，经常使用单个大写字母，从`T`开始，依次使用`U`，`V`，`W`等。
>
> 就算是多个单词`Abb`，`Acc`也没有问题，因为**泛型字母就表示一个占位符，类型检查器将根据上下文填充具体的类型**。
>
> 不过一般`T`，`E`，`K`，`V`，`U`等字母用的比较多而已

再来一个例子：

```typescript
function getTuple<T>(a: T, b: T){ 
  return [a, b]
}
const as = getTuple<string>("hello", "world");
```

我们之前还写过这样的代码：

```typescript
function myNumberFilter(arr:number[],callback:(item:number, index?:number) => boolean):number[] { 
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i];
    if (callback(item)) {
      result.push(item);
    }
  }
  return result;
}
const filterArr1 = myNumberFilter([1, 2, 3, 4, 5], item => item % 2 === 0);
console.log(filterArr1);

function filter<T>(arr:T[], callback:(item: T,index?:number) => boolean):T[] { 
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i];
    if (callback(item)) {
      result.push(item);
    }
  }
  return result;
}

const filterArr2 = filter(["xxx.js","aaa.java","bbb.md"], item => item.endsWith(".js"));
console.log(filterArr2);
```

编译之后，你会发现`myNumberFilter`，`filter`这两个函数的内部逻辑是一模一样的。

这其实更进一步验证了我们之前一直讲的，类型系统和逻辑是分离的，我们在编译时把类型修改成什么样，并不会对运行时的逻辑产生任何影响。

但是，泛型让函数的功能，在编译时更具有一般性，比接受具体类型的函数更加强大。

**泛型可以理解为一种约束。**

当我们把函数的参数注解为`fn(n:number)`的时候，参数`n`的值就被约束为了`number`类型。

同样，泛型`T`把`T`所在位置的类型约束为`T`所绑定的类型

![image-20231220185817645](./assets/image-20231220185817645.png)

当然，上面的函数是函数声明的写法，函数表达式写法也一样：

```typescript
const filter = <T>(array: T[], callback: (value: T, index?: number) => boolean): T[] => { 
	......
}
```

由于泛型本身十分的方便好用，所以在数组，对象，类型别名，以及后面要讲解的类和接口中都可以使用泛型。

只要有可能就应该使用泛型，这样写出来的代码更具有一般性，可以重复使用，并且简明扼要

## 类型别名与接口使用泛型

数组，类型别名，类和接口中都能使用泛型

数组使用泛型：

```typescript
function unique<T>(array: Array<T>): T[] { 
  return Array.from(new Set(array));
}

const arr1:number[] = [1, 2, 2, 3, 4, 4];
const arr2: Array<string> = ["a", "b", "b", "c", "d", "a"];

const arr3 = unique(arr1);
const arr4 = unique(arr2);
console.log(arr3)
console.log(arr4)
```

在类型别名中当然也能使用泛型，一般简称为泛型别名。

比如我们在获取后端数据返回内容的时候，一般都是有code，message和data，code和message都好说，但是data里面到底有什么是确定不了的，如果我们希望把返回内容封装成一个类型别名，那么就需要使用泛型

```typescript
type ResultData<T> = {
  message: string,
  code: number,
  data: T
}

type User = {
  id: number,
  name: string
  tel: string
  address?: string
}

type UserData = ResultData<User>;
```

当然泛型别名之间也能互相调用，函数中也可以调用泛型别名

```typescript
type MyEvent<T> = {
  target: T
  type: string
}

type TimedEvent<T> = {
  event: MyEvent<T>
  from: Date
  to: Date
}

const myEvent: MyEvent<HTMLButtonElement | null> = {
  target: document.querySelector("#btn"),
  type: "click"
}

const timedEvent: TimedEvent<HTMLElement | null> = {
  event: {
    target: document.querySelector("#div"),
    type: "click"
  },
  from: new Date(),
  to: new Date()
}

function triggerEvent<T>(event: MyEvent<T>): void { 
  // ...
}
triggerEvent({
  target: document.querySelector("#layer"),
  type: "click"
});
```

当然，接口中使用泛型和类型别名没啥区别。上面的代码直接将类型别名改为接口就直接使用了。

```typescript
interface MyEvent<T> {
  target: T
  type: string
}

interface TimedEvent<T> {
  event: MyEvent<T>
  from: Date
  to: Date
}
```

有时候还可以利用泛型别名给我们写TS代码带来一些方便，比如在Typescript是`strict`声明下，是不能给一个已经固定类型的定义为null值的，如果我们平时写Javascript的时候习惯了定义某些值的时候给一个null，那Typescript的这种限定就稍稍觉得有那么一点不习惯

```typescript
type Nullable<T> = T | null | undefined;

const str: Nullable<string> = null;

type User = {
  id: number,
  name: string
  tel: string
  address?: string
}

let user: Nullable<User> = null;
user = {
  id: 1,
  name: "aaa",
  tel: "123456"
}
```

当然，你也可以在函数的调用签名中使用泛型，其实就是一个特定函数的类型别名嘛，比如之前的filter函数，我们可以直接用调用签名进行约束

```typescript
function filter<T>(arr:T[], callback:(item: T,index?:number) => boolean):T[] { 
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i];
    if (callback(item)) {
      result.push(item);
    }
  }
  return result;
}
const filterArr2 = filter(["xxx.js","aaa.java","bbb.md"], item => item.endsWith(".js"));
console.log(filterArr2);
```

上面是之前函数声明的写法

```typescript
type Filter<T> = (arr: T[], callback: (item: T, index?: number) => boolean) => T[];
```

现在写成了调用签名，相当于要直接约束某个函数的写法了，所以具体在写函数的时候，就需要传递具体的类型了

```typescript
type Filter<T> = (arr: T[], callback: (item: T, index?: number) => boolean) => T[];

const myFilter: Filter<number> = (arr, callback) => {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i];
    if (callback(item)) {
      result.push(item);
    }
  }
  return result;
}
```

不要混淆类型操作

```typescript
// add
// function add<T>(a: T, b: T) { 
//   return a + b; // 加号需要有特定类型才能操作
// }

type Add<T> = (a: T, b: T) => T;

const add: Add<string> = (a, b) => a + b;
```

### 多泛型

考虑一个简单问题：创建一个通用的交换函数，它接受一个包含两个元素的数组，并返回元素交换位置后的数组

```typescript
function swap<T, U>(pair: [T, U]): [U, T] {
  return [pair[1], pair[0]];
}
const result1 = swap([2, "a"]);
const result2 = swap(['hello', { text: 'world' }]);
console.log(result1, result2)
```

继续考虑这个一个要求，如果我们要封装一个类似于数组的map函数，简单来说，给我一个数组，然后根据回调函数，我们能组装成另外一个新的数组，而这个新的数组，可能类型和原来的数组一样，也有可能不一样

```typescript
// 原生map演示
const arr = [1, 2, 3, 4, 5];
const newArr1 = arr.map((e) => e * 2);
const newArr2 = arr.map((e) => `<div>index${e}</div>`);

console.log(newArr2);
```

无论怎么样，我们自己写的话，先把这个map函数实现，我们就直接函数实现就好

```typescript
const arr = [1, 2, 3, 4, 5];
function map(arr, callback) { 
  const result = [];
  for (let i = 0; i < arr.length; i++) { 
    const item = arr[i];
    result.push(callback(item,i));
  }
  return result;
}
const t1 = map(arr, (e) => e * 2);
const t2 = map(arr, (e) => `<div>index${e}</div>`);
console.log(t1);
console.log(t2);
```

可以使用多个泛型参数：

**表示输入数组中元素类型的`T`，以及表述输出数组中的元素类型U。**

**这个map函数接受的参数一个为`T`类型的数组，一个为`T`映射为`U`的函数，最后返回一个`U`类型的数组**

```typescript
const arr = [1, 2, 3, 4, 5];
function map<T, U>(arr: T[], callback: (e: T, i?: number) => U): U[] { 
  const result = [];
  for (let i = 0; i < arr.length; i++) { 
    const item = arr[i];
    result.push(callback(item,i));
  }
  return result;
}
const t1 = map<number, number>(arr, (e) => e * 2);
const t2 = map<number, string>(arr, (e) => `<div>index${e}</div>`);
```

当然，和只有一个泛型的时候一样，在调用的时候，同样可以让Typescript自己进行类型推导

```typescript
const t1 = map(arr, (e) => e * 2);
const t2 = map(arr, (e) => `<div>index${e}</div>`);
```

**但是注意**：要么就让Typescript自己进行推导，要么就写全，不能想当然的写成一半，比如都同样是number类型，你不能想当然的认为，我在调用的时候，写一个就可以了。也就是说下面的写法是错误的：

```typescript
const t1 = map<number>(arr, (e) => e * 2); // error 应该有2个类型参数，但只获得了1个
```

## 泛型的默认类型

泛型的默认类型是一种编程语言中的特性，允许开发者在定义泛型时为其指定一个默认的类型。这意味着，如果在使用泛型时没有明确指定类型，将自动使用默认类型。

```typescript
function createArray<T = number>(length: number, value: T): T[] {
    return new Array(length).fill(value);
}

// 使用默认的泛型类型number
let numbers = createArray(3, 1); // 类型推断为number[]
```

不过这里直接给函数指定默认类型意义不大，因为函数本身就会自动的进行类型推导。

```typescript
type A<T = string> = {
    value: T;
};

// 使用默认泛型类型
let str: A = { value: "Hello" }; // T默认为string

// 明确指定泛型类型为number
let num: A<number> = { value: 123 }; // 明确指定T为number
```

我们还可以使用之前的例子

```typescript
type MyEvent<T> = {
  target: T
  type: string
}
const myEvent: MyEvent<HTMLButtonElement | null> = {
  target: document.querySelector("#btn"),
  type: "click"
}
```

之前我们声明的这个泛型别名，在用到的时候，需要声明泛型的类型。如果大部分的target都是同一个类型，那么完全可以像函数的默认参数一样，给泛型一个默认类型

```typescript
type MyEvent<T = HTMLElement | null> = {
  target: T
  type: string
}
const myEvent: MyEvent = {
  target: document.querySelector("#myButton"),
  type: "click"
}
```

## 受限的泛型

泛型确实给我们定义类型带来了方便，但是，有时候却显得约束力不太够，太过于宽泛。比如我们有时候会说，这里需要一个泛型`T`，但是这个泛型`T`就只能是一个对象，不应该是基本类型。甚至我们还想表达，这个泛型`T`应该有一个必须要具备的特殊属性，比如`length`或者`value`。也就是说，应该**为泛型设置一个上限**

在ES6中，我们可以使用`extends`来实现class类的继承，从而来表示某个类是另外一个类的子类，**在Typescript中应用了extends的这个含义，表达了一个类型和另一个类型具有兼容性，从而起到约束泛型范围的效果**

```typescript
function getObj<T extends object>(obj: T)  { 
  return obj;
}

getObj({ id: 1, name: "aaa" });

type ObjLength = {
  length: number
}

function getObjLength<T extends ObjLength>(obj: T) { 
  return obj;
}

getObjLength({ id: 1, name: "aaa", length: 2 });
getObjLength("aaa");
getObjLength([1, 2, 3, 4, 5]);
getObjLength({ id: 1, name: "aaa" }); // error
```

如果有多个泛型，同样可以：

```typescript
type ObjLength = {
  length: number
}
// 比较长度
// a > b  大于0
// a < b  小于0
// a = b  等于0
function compareLength<T extends ObjLength, U extends ObjLength>(a: T, b: U) { 
  return a.length - b.length;
}

const result = compareLength([1,2,3,4,5], "abc");
console.log(result)
```

同样，我们可以把extends扩展到对象字面量类型上，其实extends本身就是继承的意思：

```typescript
type TreeNode = {
  value: string
}
type LeafNode = TreeNode & {
  isLeaf: true
}
type InnerNode = TreeNode & {
  children: TreeNode[]
}
const a: TreeNode = { value: "a" };
const b: LeafNode = { value: "b", isLeaf: true };
const c: LeafNode = { value: "c", isLeaf: true };
const d: InnerNode = { value: "e", children: [b, c] };

function mapNode<T extends TreeNode>(node: T, f: (value: string) => string): T { 
  return {
    ...node,
    value: f(node.value)
  }
}

const a1 = mapNode(a, (v) => v.toUpperCase());
const b1 = mapNode(b, (v) => v.toUpperCase());
const c1 = mapNode(c, (v) => v.toUpperCase());
const d1 = mapNode(d, (v) => v.toUpperCase());

console.log(a1);
console.log(b1);
console.log(c1);
console.log(d1);
```

如果上面的`mapNode`函数不加以限制，T的类型根本不知道`node:T`中node是否有value属性，加以限制之后，我们就很安全的在函数中使用对象node的属性value了。**这其实是对类型的一种细化，或者说是对类型的守卫**

有时候我们想写一个类型，比如`Message`，`Message` 可以接受一个泛型，其主要作用是从泛型上读取泛型的 “message” 属性的类型。你可能会这么写：

```typescript
type Message<T> = T['message'] // error 类型“"message"”无法用于索引类型“T”
```

因为泛型`T`并不知道`message`属性是什么，**这个时候，你就可以使用泛型约束**

```typescript
type Message<T extends { message: unknown }> = T['message']

const person = {
  id:1,
  message:"hello"
}

type PersonMessage = Message<typeof person> // string
```

## 元祖的类型推导

Typescript在推导元祖的类型时会放宽要求，推导出的结果会尽量的宽泛，不在乎元祖的长度和各位置的类型，其实也就是直接会推导为数组类型

```typescript
const a = [1, true]; // (number | boolean)[]
```

然而有时候我们希望推导的结果更严格一些，把上面例子中的变量a视作固定长度的元祖而不是数组。

当然，我们可以使用类型断言`as const`，把元祖标记为只读的元祖的类型

```typescript
const a = [1, true] as const; // readonly [1, true]
```

除了使用`as const`断言之外，我们还可以利用Typescript推导剩余参数类型的方式

如果仅仅写成下面这个样子：

```typescript
function tuple<T>(...ts: T[]) { 
  return ts;
}

const t = tuple(1, 2, 3, 4); //number[]
```

得到的依然还是number类型的属性，但是如果写成下面这个样子。

```typescript
function tuple<T extends unknown[]>(...ts: T) { 
  return ts;
}
```

这个函数就完全可以替代我们声明元组的写法`const tuple = [1, true];`

**泛型约束(`T extends unknown[]`)**: 这里`T`被约束为一个扩展自`unknown[]`的类型。这意味着`T`可以是`unknown[]`的任何子类型，包括元组类型。

**剩余参数(`...ts: T`)**: 当使用`...`操作符作为函数参数时，它在运行时表现为一个数组，但在类型层面，TypeScript能够保留传递给函数的参数类型的精确性，这包括元素的类型和数量。因此，尽管`ts`在函数体内部被当作一个数组处理，TypeScript编译器仍然能够将其识别为`T`类型，这里的`T`是调用函数时根据传入参数推导出的具体元组类型

这意味着当你使用`tuple`函数时，TypeScript编译器会根据传给函数的具体参数来推导`T`的具体类型，这个类型是一个元组类型，而不仅仅是一个宽泛的数组类型

```typescript
const myTuple1 = tuple(1, 'hello', true); // 推导为元组类型 [number, string, boolean]
const myTuple2 = tuple(...["资料管理员","权限管理员","经理"]); // [string, string, string]
```

## 类型理解再升级-型变

我们先来看这个例子：

```typescript
type User = {
  id?: number,
  name: string,
}
type Animal = {
  id?: number,
  name: string,
}
type AdminUser = {
  id?: number,
  name: string,
  role: string,
}

function deleteUser(user: User) { console.log(user) }

const a1: Animal = {
  id: 1,
  name: 'animal1'
}

const u1: AdminUser = {
  id: 2,
  name: 'user2',
  role: 'admin'
}

deleteUser(a1); // OK? Error?
deleteUser(u1); // OK? Error?
```

> 答案：
>
> deleteUser(a1); 正确
>
> deleteUser(u1); 正确

### 结构化类型系统

TypeScript 的类型系统特性：**结构化类型系统**。TypeScript 比较两个类型并非通过类型的名称，而是比较这两个类型上实际拥有的属性与方法。User 与 Animal 类型上是一致的，所以它们虽然是两个名字不同的类型，但仍然被视为结构一致，这就是结构化类型系统的特性。你可能听过结构类型的别称**鸭子类型（\*Duck Typing\*）**，这个名字来源于**鸭子测试（\*Duck Test\*）**。其核心理念是，**如果你看到一只鸟走起来像鸭子，游泳像鸭子，叫得也像鸭子，那么这只鸟就是鸭子**。

因此：`deleteUser(a1);`正确

`deleteUser(u1);`为什么也是正确的？

在很多类型系统中，都有子类型与超(父)类型的概念。当然了在java，c#这种后端名义型类型系统中子类型和父类型很容易区分，他们必须要`extends`，`implements`关键字。

但是在TS中，是通过结构进行区分的，不一定强制需要`extends`，`implements`关键字标注父子关系。比如上面的`User`和`AdminUser`。

明明`u1`多了一个属性`role`，这是因为，**结构化类型系统**认为 `AdminUser` 类型完全实现了 `User` 类型。至于额外的属性 `role`，可以认为是 `AdminUser` 类型继承 `User` 类型后添加的新属性，即此时 `AdminUser` 类型可以被认为是 `User` 类型的子类型。

### 协变

在很多类型系统中，都有**型变**的概念，也就是类型变化的意思，在型变的系统中，

子类型可以赋值给父类型，叫做**协变**

父类型可以赋值给子类型，叫做**逆变**

之前的基础类型，我们一直在强调类型兼容性的问题，不同的类型当然没有兼容性可言，要谈兼容性，至少需要父子关系。至于所谓父子关系的兼容性，一般都具有下面的含义：

> 给定两个类型A和B，假设B是A的子类型，那么在需要A的地方都可以放心使用B

![image-20240226103220252](./assets/image-20240226103220252.png)

从上图中可以看出：

*   Array是Object的子类型，需要Object的地方都可以使用Array
*   Tuple是Array的子类型，需要Array的地方都可以使用Tuple
*   所有类型都是any的子类型，需要any的地方，任何类型都能用
*   never是所有类型的子类型。
*   字面量类型是对应基础类型的子类型，需要基础类型的地方都能使用字面量类型

对于**结构化类型，主要的型变方式就是协变**。因此，

*   `AdminUser` 是`User`的子类型，那么需要`User`的地方，就都可以使用`AdminUser`

`deleteUser(u1);`是正确的，不会报错。

不过这仅仅是协变的基础形态，因为对于结构比较复杂对象来说，每一个具体的属性，都有可能还是比较复杂的形态。

```typescript
type ExistUser = {
  id: number,
  name: string,
}
type LegacyUser = {
  id?: number | string,
  name: string,
}

const u2: ExistUser = {
  id: 1,
  name: 'user1'
}

const u3: LegacyUser = {
  id: 3,
  name: 'user3'
}

deleteUser(u2); // OK? Error?
deleteUser(u3); // OK? Error?
```

新加了两种类型，注意和之前`User`类型的区别主要在`id`这个属性上

```typescript
User       ---> id ---> number | undefined

ExistUser  ---> id ---> number 

LegacyUser ---> id ---> number | string | undefined
```

也就是说，每个类型的id属性的类型是不一样的，这里是联合类型，联合类型也有子类型和父类型的兼容关系。联合类型的父子关系的区分和基础类型是一样的。简单来说，**越具体的，越形象化的，就是子类型**

> "hello" 字面量类型 比 string类型 更具体，那么"hello"字面量类型就是string类型的子类型
>
> \[number, number]元组类型比数组类型更具体，那么元组类型就是数组类型的子类型
>
> `a | b` 联合类型 比 `a | b | c` 联合类型更具体，那么 `a | b` 就是 `a | b | c` 的子类型
>
> 当然，如果你不能理解上面为啥 `a | b` 就是 `a | b | c` 的子类型，你可以这么想， 你妈你去市场买水果，买 `梨子 | 苹果` 肯定比买  `梨子 | 苹果 | 西瓜`  更具体

因此，就`id`这一个属性来说：

```typescript
ExistUser < User < LegacyUser
```

由于另外一个属性是一样的，所以：

```typescript
ExistUser < User < LegacyUser
```

那么我们就可以得出结论

```typescript
deleteUser(u2); 正确

deleteUser(u3); 

错误  `id`类型不兼容，不能将`number | string | undefined`赋值给`number | undefined`
不能把父类型赋值给子类型
```

**typescript对于结构（对象和类）的属性类型进行了协变**，也就是说，**如果想保证A对象可赋值给B对象，那么A对象的每个属性都必须是B对象对应属性的子类型**。

**如果A是B的子类型，那么我们可以说由A组成的复合类型（例如数组和泛型）也是B组成相应复合类型的子类型**

```typescript
type Pet = {
  name: string;
};

type Dog = Pet & {
  breed: string;
}

const dogs: Dog[] = [
  {
    name: 'Max',
    breed: 'Labrador',
  },
  {
    name: 'Rusty',
    breed: 'Dalmatian',
  },
];

const pets: Pet[] = dogs;

type Arrs<T> = {
  arr: T[];
}

const arrs1: Arrs<Dog> = {
  arr: dogs,
}
const arrs2: Arrs<Pet> = arrs1;
```

### 多余属性检查

正是由于有协变这个特性，有时候又会给我们写代码增加一些困惑。

```typescript
let u4: User = {
  id:1,
  name: 'user3',
  role: 'admin' // role 不在User类型中
}

let u5 = u1;
```

如果是函数中也是一样：

```typescript
deleteUser(u1);  // 正确
deleteUser({ id: 2, name: 'user2', role: 'admin' }); // 错误
```

由于有协变，我们可以把`AdminUser`类型的u1对象看做是`User`类型的子类型，然后我们可以赋值。

但是如果我们直接赋值，如果多写了属性，提示错误，这个我们也应该能理解，标注了是`User`类型，但是你却多写了其他属性，TS当然应该帮我们提示错误才对。而且对于这种和标注类型不匹配的检查，在TS中就叫做**多余属性检查**。

**只要将一个直接字面量赋值给变量、方法参数或者构造函数参数，就会触发多余属性检查**

当然，就算直接赋值一个字面量对象，你能自己确定是什么类型，直接用类型断言处理一下也可以。

```typescript
deleteUser({ id: 2, name: 'user2', role: 'admin' } as User);
```

## class也是结构化类型

先来看一下讲过的协变内容：

```typescript
type Animal = {
  eat(): void;
}
type Pet = Animal & {
  run(): void;
}
type Dog = Pet & {
  bark(): void;
} 
```

Animal、Pet和Dog，很明显具有逐层的父子关系

```typescript
let a: Animal = {
  eat() { console.log('eat') }
}

let p: Pet = {
  eat() { console.log('eat') },
  run() { console.log('run') }
}

let d: Dog = {
  eat() { console.log('eat') },
  run() { console.log('run') },
  bark() { console.log('bark') }
}

function feed(pet: Pet) { 
  pet.run();
  return pet;
}

feed(a); // Error
feed(p); 
feed(d); 
```

顺便提一句，使用class类也是一样的，关于类的基本使用，和Javascript是一样的。而且父子层级关系也是一样。关于类型的一些问题，我们在后面再慢慢解释

```typescript
class Animal{ 
  eat() { console.log('eat') }
}

class Pet extends Animal{ 
  run() { console.log('run') }
}

class Dog extends Pet{ 
  bark() { console.log('bark') }
}

let a = new Animal();
let p = new Pet();
let d = new Dog();

function feed(pet: Pet) { 
  pet.run();
  return pet;
}

feed(a); // Error
feed(p); 
feed(d); 
```

无论怎么样，关于协变的内容和之前是一样的，因为**class类也是结构化类型**，子类型的值是可以传递到需要父类型的地方。

## 逆变

但是，如果是函数呢？

```typescript
function clone(f: (p: Pet) => Pet): void { 
  // ...
}
```

现在有不同的函数

```typescript
function petToPet(p: Pet): Pet { 
  return new Pet();
}

function petToDog(p: Pet): Dog { 
  return new Dog();
}

function petToAnimal(p: Pet): Animal { 
  return new Animal();
}
```

将函数传递到`clone`函数中

```typescript
clone(petToPet);
clone(petToDog);
clone(petToAnimal); // error "类型“(p: Pet) => Animal”的参数不能赋给类型“(p: Pet) => Pet”的参数
```

`petToDog`可以传递过去，但是petToAnimal却报错了。为什么呢？我们用伪代码模拟一下：

```typescript
function clone(f: (p: Pet) => Pet): void { 
  // 伪代码
  let parent = new Pet();
  let child = f(parent);
  child.run(); // 不安全
}
```

如果传给`clone`函数的`f`返回的是`Animal`，那就不能调用`.run`方法。所以在编译时，`Typescript`会确保传入的函数至少返回一个`Pet`

由此可以推断：**函数和函数之间，在其他都一致的情况下，如果一个函数的返回类型是另一个函数返回类型的子类型，那么函数的返回类型是协变的**

那么函数的参数类型呢？

```typescript
function petToPet(p: Pet): Pet { 
  return new Pet();
}
function animalToPet(a: Animal): Pet { 
  return new Pet();
}
function dogToPet(d: Dog): Pet { 
  return new Pet();
}
```

将函数传递到`clone`中

```typescript
clone(petToPet);
clone(animalToPet);
clone(dogToPet); // Error "类型“(d: Dog) => Pet”的参数不能赋给类型“(p: Pet) => Pet”的参数
```

`animalToPet`传递过去可以，但是`dogToPet`却报错了，我们还是可以通过伪代码分析一下：

```typescript
function dogToPet(d: Dog): Pet {
  d.bark(); // 调用子类型的特有函数
  return new Pet();
}
```

现在把`dogToPet`传递给`clone`，如果`clone`函数中是Pet的实例，那么这就是不安全的。因为`.bark()`只在`Dog`中定义了，不是所有的`Pet`都定义

也就是说：**函数和函数之间，函数的参数个数一致的情况下，函数的参数是逆变的，也就是函数参数的父类型可以赋值给子类型**

总结来说，**在不考虑`this`的情况下，满足以下条件，可以说函数A是函数B的子类型**

1、函数A的参数数量小于或等于函数B的参数数量

2、函数A的返回类型是函数B返回类型的子类型，也就是协变的

3、函数A的各个参数的类型是函数B相应参数的父类型，参数是逆变的

> 考虑到历史遗留问题，Typescript中的函数其实默认会对参数和this类型做协变，这样并不安全，因此`strict`家族就有`strictFunctionTypes`，默认打开`strict:true`。当然也会打开`strictFunctionTypes:true`

# 类型编程

## 索引签名(映射)类型

```typescript
type User = {
  name: string
  age?: number
  sex?: string
}
```

前面的代码中，我们可以通过修饰符`?`限定有哪些属性值，但是最多也就是name，age和sex这三个属性，无非也就是age和sex这两个属性写与不写的问题了。

如果希望在Typescript中也能动态的添加属性，还是不行，这个时候我们可以借助**索引签名类型（Index Signatures）**

```typescript
type User = {
  [key: string]: string
}
const user: User = {
  name: 'hayes',
  sex: '男'
}
```

> `[key:T]:U`这种写法称为索引签名，相当于通过这种简单的方式告诉Typescript，指定的对象可能有更多的键。基本的意思是：“在这个对象中，类型为T的键，对应的值为U类型”

在这个例子中我们声明的键的类型为 string（`[key: string]`），这也意味着在实现这个类型结构的变量中**只能声明字符串类型的键**

但由于 JavaScript 中，对于 `user[prop]` 形式的访问会将**数字索引访问转换为字符串索引访问**，也就是说， `user[123]` 和 `user['123']` 的效果是一致的。因此，在字符串索引签名类型中我们仍然可以声明数字类型的键。类似的，symbol 类型也是如此：

```javascript
const user: User = {
  name: 'hayes',
  sex: '男',
  123: '123',
  [Symbol('a')]: 'symbol'
}
```

索引签名类型也可以和具体的键值对类型声明并存，但是需要注意，**具体的键值类型也需要符合索引签名类型的声明**：

```typescript
type User = {
  [key: string]: string
  name: string
  // age:number //error
}
```

如果希望这里的age不报错，上面的索引签名类型**可以使用联合类型**

```typescript
type User = {
  [key: string]: string | number | symbol | undefined
  name: string
  age:number 
}
```

> 索引签名类型最常见场景是在重构 JavaScript 代码的时候或者创建类型声明的时候，为内部属性较多的对象声明一个 any 的索引签名类型，以此来暂时支持**对类型未明确属性的访问**

```typescript
type AnyTypeHere = {
  [key: string]: any;
}
```

而且，之前我们必须声明属性明确的对象字面量类型，这对于有些时候声明一个空的对象就不太友好，但是又不能直接声明对象为obj，那么这里的索引签名类型就非常合适这个场景了。

```typescript
type AnyTypeHere = {
  [key: string]: any;
}

let obj: AnyTypeHere = {
  name: "jack",
  age: 13
}
```

其实，Typescript也专门提供了一个类似的工具类型[Record](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)，方便这种情况我们的使用

## `keyof`

`keyof` 操作符。它可以将对象中的所有键转换为对应字面量类型，然后再组合成联合类型。

```typescript
type User = {
  id: number
  name: string
  age: number
}

type UserKeys = keyof User // keyof User = 'id' | 'name' | 'age'
```

在 VS Code 中悬浮鼠标只能看到 `keyof User`，看不到其中的实际值，你可以这么做

```typescript
type UserKeys = keyof User & {} // "id" | "name" | "age"
```

甚至我们可以结合这`typeof`，直接从一个对象上，获取这个对象键的所有联合类型

```typescript
const user = {
  id: 1,
  name: 'hayes',
  age: 19
}
type UserKeys = keyof typeof user // "id" | "name" | "age"
```

也可以和方括号运算符结合

```typescript
type Person = {
  age: number;
  name: string;
  sex: boolean;
};

// number|string|boolean
type A = Person[keyof Person];
```

结合着泛型，方括号运算符以及extends受限的泛型，可以直接重写之前我们在重载中写过的代码：

```typescript
type TagName = keyof HTMLElementTagNameMap;

function createElement<T extends TagName>(tag: T): HTMLElementTagNameMap[T] { 
  return document.createElement(tag);
}

const a = createElement("a"); // ok
```

## `in` 运算符遍历

前面讲了in运算符在Typescript可以用来检查属性，在控制流中实现对类型的守卫。

除了类型守卫的作用，`in` 运算符还能遍历联合类型的每一个成员类型

```typescript
type U = 'a'|'b'|'c';

type Foo = {
  [key in U]: string;
};
// 等同于
// type Foo = {
//   a: string,
//   b: string,
//   c: string
// };
```

上面的讲解`keyof`的时候，不是用到了这样的写法

```typescript
type A = keyof Person;
```

那完全可以把`keyof`放入到索引中使用

```typescript
type User = {
  readonly id: number,
  name: string
  tel: string
  address?: string
}

type CopyUser = {
  [key in keyof User]: User[key]
}

const u: CopyUser = {
  id: 1,
  name: "aaa",
  tel: "123456",
  address: "beijing"
}
```

现在固定了`keyof User`，那么我们可以使用泛型，增加一般性

```typescript
type Copy<T> = {
  [key in keyof T]: T[key]
};

const u: Copy<User> = {
  id: 1,
  name: "aaa",
  tel: "123456",
  address: "beijing"
}

type Animal = {
  name: string,
  age: number,
  color: string,
  type: string
}

const dog: Copy<Animal> = {
  name: "jack",
  age: 3,
  color: "black",
  type: "dog"
}
```

> **注意：** **`keyof T`** 这两个的结合得到的是一个联合类型`string | number | symbol`，因为`T`是泛型，并不知道`T`类型的每个键到底是什么类型，可以看一下`keyof any`的结果
>
> 当然`[key in keyof T]`现在这样写没有什么问题，但是如果后面要和as，和模板字符串类型连用的话，要注意类型的转换，最好直接让键就是`string`类型
>
> `[key in keyof T & string]`

## 类型编程的理解

### 属性修饰符

我们类型编程的代码已经逐步过渡成对泛型的处理：

```typescript
type User = {
  readonly id: number;
  name: string;
  tel: string;
  address?: string;
}

type CopyUser = {
  [key in keyof User]:User[key]
}

type Copy<T extends object> = {
  [key in keyof T]:T[key]
}
```

上面的`Copy<T>`类型只需要我们稍稍做修改，就能成为一个很有用的新的类型别名

```typescript
type MyReadonly<T> = {
  readonly [key in keyof T]: T[key]
}
```

就在之前的代码签名加了`readonly`，这个类型别名就能实现将你传递的类型T所有的属性变为`readonly`

```typescript
type User = {
  readonly id: number,
  name: string
  tel: string
  address?: string
}

type MyReadonly<T> = {
  readonly [key in keyof T]: T[key]
}

type ReadonlyUser = MyReadonly<User>

const u: ReadonlyUser = {
  id: 1,
  name: "jack",
  tel: "135678",
  address: "beijing"
}

u.id = 2; // error 无法分配到 "id" ，因为它是只读属性
u.name = "tom";// error 无法分配到 "name" ，因为它是只读属性
```

又或者说，直接在后面加上`?`，就能将原来类型中所有的属性变为可选

```typescript
type MyPartial<T> = {
  [key in keyof T]?: T[key]
}

type OptionalUser = MyPartial<User>

const u: OptionalUser = {
  id: 1,
  name: "jack"
}
```

`MyReadonly`是[`Readonly<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#readonlytype)的具体实现

`MyPartial`是[`Partial<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype)的具体实现

其实，这种在现有类型的基础上创建新的类型的方式，在TS中也有专门的称呼：**映射类型（Mapped Types）**，其实和索引签名类型很类似，差别只是**索引签名**用于定义对象可以有哪些类型的键和值，适用于属性名未知或动态的情况。**映射类型**则允许你在现有类型的基础上创建新的类型，通过对原始类型的属性进行转换或应用修饰符，来满足更具体的类型设计需求

### 修饰操作符`+`，`-`

其实上面的`readonly`与`?`的写法是简写，具体应该是给原来的类型**加上`readonly`**，给原来的类型**加上`?`**

*   `+`修饰符：写成`+?`或`+readonly`，为映射属性添加`?`修饰符或`readonly`修饰符。

```typescript
type MyReadonly<T> = {
  +readonly [key in keyof T]: T[key]
}

type MyPartial<T> = {
  [key in keyof T]+?: T[key]
}
```

既然有`+`，那就有`-`

*   `–`修饰符：写成`-?`或`-readonly`，为映射属性移除`?`修饰符或`readonly`修饰符。

```typescript
type MyRequired<T> = {
  -readonly [key in keyof T]-?: T[key]
}
const u: MyRequired<User> = {
  id: 1,
  name: "jack",
  tel: "135678",
  address: "beijing" // 不写现在会报错，因为已经移除了可选属性
}
u.id = 2; // ok,因为已经移除了只读属性
```

### 泛型编程的理解

Javascript的编程大家很熟悉，如果我们想处理一个值，然后返回一个新的值，理所应当的想到的就是函数

```typescript
function myPartial(type){
  const newType = getOptional(type);
  ......
  return newType
}
const type = {xxxxxx};
const newType = myPartial(type);
```

上面的伪代码使用函数无非就两步：

1、声明函数，传入参数

2、调用函数，获取到新的返回值

**如果我们操作类型，也能像Javascript的函数处理一样，操作旧类型，然后得到了新的类型**，那就很方便了。

```typescript
// 可以当做是函数，可以接受任意类型。
// 由于是这里的 “Type” 形参，因此理什么名字都无所谓，和函数的形参名是一个意思。
type MyPartial<Type> = { todos... }
// 可以当做是函数调用，调用的时候传入了具体的类型 User
// 返回了新的类型 PartialedUser
type PartialedUser = MyPartial<User>
```

来看一下有多像：

**声明的时候**

![image-20231228173727324](./assets/image-20231228173727324.png)

**调用的时候**

![image-20231228174036872](./assets/image-20231228174036872.png)

最后只需要将声明中`{todos...}`相关语法，换成Typescript的语法就行了

```typescript
type MyPartial<T> = {
  [key in keyof T]?: T[key]
}
```

有了这个理论，我们来看之前的映射类型，我们写了这样的代码：

```typescript
type AnyTypeHere = {
  [key: string]: any;
}
```

这样写肯定是有一定缺陷的，固定了键的类型，而且值的类型是any，当然我们介绍了Record工具的用法，可以通过Record工具，帮我们定义需要的泛型。这个简单工具，我们完全也可以自己实现。

```typescript
// 对于js来说，我们对值操作
function MyRecord(key,value){
  // todos...
  return {....}
}
```

```typescript
// 对于TS来说，我们对类型操作
type MyRecode<K,V> = {
  // todos......
}
K 我们需要限定一下类型，而V传入什么类型，就应该是什么类型。那这个不是就很简单吗？
type MyRecode<K extends string | number | symbol,V> = {
  [key in K]:V
}

```

## 关联泛型

如果现在希望实现这么一个效果，在原有对象类型的属性上进行挑选，根据挑选属性的结果，形成新的类型

```typescript
type User = {
  readonly id: number,
  name: string
  tel: string
  address?: string
}

// 比如挑选name和tel属性,形成下面的类型

type UserPick = {
  name: string
  tel: string
}
```

```typescript
type MyPick<T, K extends keyof T> = {
  [key in K]: T[key]
}

type Admin = MyPick<User, "name"| "tel">;

const u: Admin = {
  name: "aaa",
  tel: "123456"
}
```

**关键点在于：**

1、确定需要的泛型参数个数

2、第二个泛型参数的类型应该来源于第一个参数

## 方括号运算符常见操作

### 获取值的类型

```typescript
type User = {
  readonly id: number,
  name: string
  tel: string
  address?: string
}

// type ValueType = User['id' | 'name'];
type ValueType = User[keyof User];

// 泛型
type MyReadonly<T> = {
  +readonly [key in keyof T]: T[key]
}
```

数组一样可以处理

```typescript
const arr = ["admin", "user", "client"];
type ArrType = typeof arr[number]; // string
```

将上面的数组通过`as const`转为只读元组类型之后，得到的是具体字面量类型的联合

```typescript
const arr = ["admin", "user", "client"] as const;
type ArrType = typeof arr[number]; // "admin" | "user" | "client"
```

当然，我们也能写成泛型工具

```typescript
type ArrType<T extends readonly any[]> = T[number];
type A = ArrType<["admin", "user", "client"]>;
```

### 获取数组的长度

可以通过`['length']`获取元组类型的具体长度number字面量类型，注意如果仅仅是数组，只能获取number类型

```typescript
const arr = ["admin", "user", "client"] as const;
type Len = typeof arr['length'] 
let n:Len = 3
```

同样也能写成泛型工具：

```typescript
type ArrLen<T extends readonly any[]> = T['length'];
type B = ArrLen<[1, 2, 3, 4, 5, 6]>; //6
```

### 结合泛型使用扩展运算符

比如现在希望写一个泛型工具，实现两个元组类型的拼接

```typescript
type Result = Concat<[1,2],[3,4]>; //[1,2,3,4]
```

咋一看没啥思路，但是其实ts和js一样，支持`... Spread扩展运算符`

```typescript
type Concat<T extends any[], U extends any[]> = [...T, ...U];
type C = Concat<[1, 2, 3, 4], ["a", "b", "c"]>;
```

## 条件类型与类型兼容性

条件类型是ts中非常强大的功能，看起来有点像 JavaScript 中的条件表达式（`条件 ? true 表达式 : false 表达式`）：

> SomeType extends OtherType ? TrueType : FalseType
>
> 当 `extends` 左边的类型可以赋值给右边的类型时（`extends`左边的类型与右边兼容时），你将获得第一个分支（“true” 分支）中的**类型**；否则你将获得后一个分支（“false” 分支）中的**类型**。

不过首先要解惑的是，为什么使用`extends`?，而不是`===`或者其他运算符。

> 这是因为在类型层面中，对于能够进行赋值操作的两个变量，我们**并不需要它们的类型完全相等，只需要具有兼容性**，而两个完全相同的类型，其 extends 自然也是成立的。

```typescript
type T = 1 extends number ? true : false;  // true
```

在实际操作中，我们经常会使用条件类型来判断一个类型和另一个类型是否兼容

```typescript
type T1 = 1 extends number ? true : false;  // true
type T2 = "1" extends number ? true : false;  // false
type T3 = string extends object ? true : false;  // false
type T4 = { a: 1 } extends object ? true : false;  // true
type T5 = { a: 1, b: 2 } extends { a: 1 } ? true : false;  // true
type T6 = { a: 1 } extends { a: 1, b: 2  } ? true : false;  // false
type T8 = string extends {} ? true : false; // true
```

大家可以下去自己慢慢测试类型兼容性。

但是，下面的代码会让你产生困惑：

```typescript
type T9 = {} extends object ? true : false; // true
type T10 = object extends {} ? true : false; // true
type T11 = {} extends Object ? true : false; // true
type T12 = Object extends {} ? true : false; // true
type T13 = Object extends object ? true : false; // true
type T14 = object extends Object ? true : false; // true
```

这三个建议大家不需要细究，知道他们有这个问题：你中有我，我中有你。这是\*\*TS“系统设定”\*\*的问题。

记住给大家的这个图：

> **原始类型 < 原始类型对应的装箱类型 < Object 类型**

其实还有更神奇的：

```typescript
type T15 = string extends any ? true : false; // true
type T16 = Object extends any ? true : false; // true
type T17 = Object extends unknown ? true : false; // true

type T18 = any extends Object ? 1 : 2; // 1 | 2
type T19 = any extends "Hello" ? 1 : 2; // 1 | 2

type T20 = unknown extends any ? 1 : 2; // 1
type T21 = any extends unknown ? 1 : 2; // 1
```

是不是很神奇？实际上，还是因为**TS“系统设定”的原因，因为any其实从系统底层的意义来说，就是为了保证和js的兼容性存在的。大家不需要纠结。记住**any/unknown是所有类型的顶层类型就行

别忘记，`never`类型是所有类型的子类型

```typescript
type T22 = never extends "Hello" ? true : false; // true
type T23 = "Hello" extends never ? true : false; // false
```

## 条件类型与泛型

条件类型当然可以和泛型结合，然后组合出很多类型编程相关的处理。

我们可以定义一个泛型类型`IsString`，根据`T`的类型，判断返回的具体类型是`true`还是`false`:

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false
type C = IsString<"abc">; // true
type D = IsString<123>; // false

```

再来有下面的题目：

实现一个 `IF` 类型，它接收一个条件类型 `C` ，一个判断为真时的返回类型 `T` ，判断为假时的返回类型 `F`。 `C` 只能是 `true` 或者 `false`， `T` 和 `F` 可以是任意类型。

```typescript
type A = If<true, 'a', 'b'>;  // 'a'
type B = If<false, 'a', 'b'>; // 'b'
```

这就非常的简单了：

```typescript
type If<C extends boolean, T, F> = C extends true ? T : F;
```

> 若位于 `extends` **右侧的类型**包含位于 `extends` **左侧的类型**(即**狭窄类型 extends 宽泛类型**)时，结果为 true，反之为 false。
>
> 这对于基础类型和字面量类型来说大家很容易分辨。如果是对象呢？
>
> **当 `extends` 作用于对象时，若在对象中指定的 key 越多，则其类型定义的范围越狭窄**，对象字面量的兼容性问题是我们一直提及的，希望大家注意。

上面这句话，其实我们之前在受限的泛型中已经感受过了

```typescript
type ObjLength = {
  length: number
}

function getObjLength<T extends ObjLength>(obj: T) { 
  return obj;
}
getObjLength("Hello World");
getObjLength([1, 2, 3]);
getObjLength({ id: 1, length: 2 });
```

函数中传入的泛型T只要拥有`length: number`属性，就兼容。在条件类型中同样适用

```typescript
type Result = { a: string, b: boolean } extends { a: string } ? true : false // true
```

`extends`左边的对象字面量类型`{ a: string, b: boolean }`拥有两个属性，右边的对象字面量类型`{ a: string }` 只有一个属性，左边有更多的属性，并且和右边有一样的属性`{ a: string }` 。那么我们就可以说对象字面量类型`{ a: string, b: boolean }`和`{ a: string }` 类型兼容，因此上面的`Result`的类型为`true`

上面的代码中不是写过这样的代码吗？

```typescript
type Message<T extends { message: unknown }> = T['message']

const person = {
  id:1,
  message:"hello"
}

type PersonMessage = Message<typeof person>
```

如果没有message类型现在这里的代码typescript会提示报错，我们也能通过判断让其获取其他类型

```typescript
type Message<T> = T extends { message: unknown } ? T['message'] : never

const person = {
  id:1,
  // message:"hello"
}

type PersonMessage = Message<typeof person>  // never
```

比如还能根据方括号运算符的特点，直接提取数组的类型

```typescript
type Flatten<T> = T extends any[] ? T[number] : T;

type Str = Flatten<string[]>; // string
type Num = Flatten<number[]>; // number

const arr = [
  { id: 1, name: "aaa" },
  { id: 2, name: "bbb" },
  { id: 3, name: "ccc" }
];

// 对象字面量类型 {id: number, name: string}
type A = Flatten<typeof arr>; 
```

来写一个现在看起来稍微离谱的写法：

```typescript
type GetType<T> = T extends string ? "string"
  : T extends number ? "number"
  : T extends bigint ? "bigint"
  : T extends boolean ? "boolean"
  : T extends symbol ? "symbol"
  : T extends undefined ? "undefined"
  : T extends null ? "null"
  : T extends any[] ? "array"
  : T extends Function ? "function"
  : "object"
  
type T0 = GetType<string> // "string"
type T1 = GetType<123n> // "bigint"
type T2 = GetType<true> // "boolean"
type T3 = GetType<() => void> // "function"
type T4 = GetType<[]> // "array"
type T5 = GetType<{}> // "object"
type T6 = GetType<null> // "null"
```

再来上点难度：**实现泛型工具Merge**

将两个类型合并成一个类型，第二个类型的键会覆盖第一个类型的键。

```typescript
type foo = {
  name: string;
  age: string;
};

type bar = {
  age: number;
  sex: string;
};

type Result = Merge<foo, bar>;
//type Result = {
//  name: string;
//  age: number;
//  sex: string;
//}
```

```typescript
type Merge<F, S> = {
  // 遍历所有的 key,联合类型默认会去重
  [P in keyof F | keyof S]: P extends keyof S // 如果P包含在keyof S中
    ? // 直接取后者的值的类型，保证后者类型覆盖前者
      S[P]
    : // 如果是前者的属性
      P extends keyof F
    ? // 返回前者的类型
      F[P]
    : // 不会走到这一流程
      never;
};
```

## 分布式条件与特性

### 分布(分发)式条件特性

条件类型在结合**联合类型+泛型**使用时，会触发分布式条件特性

| 分布式条件类型                    | 等价于                         |                              |                              |                            |                               |
| -------------------------- | --------------------------- | :--------------------------- | :--------------------------- | :------------------------- | :---------------------------- |
| `string extends T ? A : B` | `string extends T ? A : B`  |                              |                              |                            |                               |
| \`(string                  | number) extends T ? A : B\` | \`(string extends T ? A : B) | (number extends T ? A : B)\` |                            |                               |
| \`(string                  | number                      | boolean) extends T ? A : B\` | \`(string extends T ? A : B) | (number extends T ? A : B) | (boolean extends T ? A : B)\` |

上节课不是写过这样的类型工具吗

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false
type C = IsString<"abc">; // true
type D = IsString<123>; // false
```

如果我们传入的`T`是一个联合类型，那么就会触发分布式特性

```typescript
type IsString<T> = T extends string ? 1 : 2;
type E = IsString<"a" | true | 1>; // 1 | 2
```

我们可以写的再灵活一些。比如我们定义下面的类型：

```typescript
type MyInclude<T, U> = T extends U ? T : never;
```

我们可以这样使用：

```typescript
type A = "a" | "b" | "c";
type B = "a" | "b";
type C = MyInclude<A, B>; // a | b
```

其实`MyInclude`干了类似于下面的事情：

```typescript
type C = MyInclude<"a", "a" | "b">
  | MyInclude<"b", "a" | "b">
  | MyInclude<"c", "a" | "b">; 
```

我们可以替换为具体的定义来理解一下：

```typescript
type C = ("a" extends "a" | "b" ? "a" : never)
	| ("b" extends "a" | "b" ? "b" : never)
	| ("c" extends "a" | "b" ? "c" : never)
```

这样其实得到结果：

```typescript
type C = "a" | "b" | never
```

最后根据never的特性，直接省略掉，得到最后的结果

```typescript
type C = "a" | "b"
```

上面`MyInclude`这个代码例子其实完全可以反过来，又形成另外一个类型：

```typescript
type MyExclude<T, U> = T extends U ? never : T;

type A = "a" | "b" | "c";
type B = "a" | "b";
type C = MyExclude<A, B>; // c
```

大家可以按照上面的步骤，自行分析一下

`MyInclude`实际上是[Extract\<Type, Union>](https://www.typescriptlang.org/docs/handbook/utility-types.html#extracttype-union)工具类型的实现

`MyExclude`实际上是[Exclude\<UnionType, ExcludedMembers>](https://www.typescriptlang.org/docs/handbook/utility-types.html#excludeuniontype-excludedmembers)工具类型的实现

根据[Exclude\<UnionType, ExcludedMembers>](https://www.typescriptlang.org/docs/handbook/utility-types.html#excludeuniontype-excludedmembers)和[Pick\<Type, Keys>](https://www.typescriptlang.org/docs/handbook/utility-types.html#picktype-keys)工具还能实现和[Pick\<Type, Keys>](https://www.typescriptlang.org/docs/handbook/utility-types.html#picktype-keys)工具相反的效果

```typescript
type MyOmit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>> 
```

```typescript
type Foo = {
	name: string
	age: number
}

type Bar = MyOmit<Foo, 'age'> //{ name: string }
```

MyOmit的实现，其实就是[Omit\<Type, Keys>](https://www.typescriptlang.org/docs/handbook/utility-types.html#omittype-keys)工具类型的实现

这几个工具，我们可以做个案例来练习一下，比如有如下对象字面量类型：

```typescript
type User = {
  id: number
  name: string
  age: number
  tel: string
  address: string
}
```

现在希望实现一个工具类型，将选择键名设置为可选，比如，如果设置age，tel和address，那么经过工具类型转换之后，上面的类型别名就会变为：

```typescript
type User = {
  id: number
  name: string
  age?: number
  tel?: string
  address?: string
}
```

```typescript
// type RequiredPick = Omit<User, "age"|"tel"|"address"> 
// type PartialPick = Partial<Pick<User, "age" | "tel" | "address">>

// type OptionalPick = RequiredPick & PartialPick
// let user: OptionalPick = {
//   id: 1,
//   name: "John",
// }

type OptionalPick<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>; 

let user: OptionalPick<User, "address" | "age" | "tel"> = {
  id: 1,
  name: "John",
}
```

最后，**触发分布式条件类型需要注意两点：**

1、类型参数需要通过泛型参数的方式传入，也就是下面这种直接写死的是不行的

```typescript
// 始终都是"no"
type A = string | number | boolean extends string | number ? "yes" : "no";  
```

2、类型参数需要是一个联合类型，并且条件中的泛型参数不能被包裹，比较下面两个结果的区别

```typescript
type B<T> = T extends any ? T[] : never;
type C<T> = [T] extends any ? T[] : never;

type D = B<string | number>;  // string[] | number[]
type E = C<string | number>;  // (string | number)[]Ò
```

## 映射类型的属性过滤

上面我们通过`Pick` + `Exclude`实现了`Omit`类型工具，那我们能不能完全自己实现，不借助已有的类型工具呢？也可以，不过我们需要掌握一个技巧：通过`as + never`实现属性过滤的效果

```typescript
type User = {
  readonly id: number,
  name: string
  tel: string
  address?: string
}

type MyOmit<T, K extends keyof T> = {
  [P in keyof T as P extends K ? never : P]: T[P]
}

type A = MyOmit<User, "tel" | "address">; //  {readonly id: number; name: string}
```

在例子中，映射 `K in keyof T` 获取类型 T 的每一个属性以后，后面紧跟着`as`其实是可以为键重新映射命名的

不过现在，它的键名重映射 `as P extends K ? never : P`，使用了条件运算符，又会触发分布式处理

> "id" ---> "tel" | "address" ? never : "id"
>
> "name" ---> "tel" | "address" ? never : "name"
>
> "tel" ---> "tel" | "address" ? never : "tel"
>
> "address" ---> "tel" | "address" ? never : "address"
>
> "id" |  "name" | never | never ---> "id" |  "name"

我们还能再升级一下，比如：只保留User值类型是string类型的，生成新的类型

```typescript
type PickStringValueType<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K]
}
type FilteredUser = PickStringValueType<User> //{name:string, tel:string}
```

当然，你想反过来，去掉值类型是string类型的，将`K`和`never`换个位置就行了

其实上面做的更加普遍性一些，就完全可以写成一个类型工具：

```typescript
type PickByType<T, U> = {
  [P in keyof T as T[P] extends U ? P : never]: T[P];
};

type B = PickByType<User, number> // { readonly id: number }
```

## `infer`

通过使用`infer`关键字，还可以在**条件类型中声明泛型类型**。

```typescript
// type Flatten<T> = T extends any[] ? T[number] : T;
type Flatten<T> = T extends (infer U)[] ? U : T;
type T1 = Flatten<number[]>; // number
type T2 = Flatten<string>; // string
const arr = [
  { id: 1, name: "aaa" },
  { id: 2, name: "bbb" },
  { id: 3, name: "ccc" }
];

// 对象字面量类型 {id: number, name: string}
type T3 = Flatten<typeof arr>;
```

对比之前方括号运算符`T[number]`其实使用`infer`关键字之后，我们的类型代码更易读了。如果你不是对方括号运算符那么的熟悉，`T[number]`的写法本身就很具有迷惑性。

`infer`，意为推断，如 `infer U` 中 `U` 就表示 **待推断的类型**，你完全可以先把这里的`infer U`看做`any`，当执行时，typescript推导出具体的类型，并将类型赋值给`U`

比如，我们希望获取数组第一个元素的类型：

```typescript
type arr1 = ['a', 'b', 'c'];
type arr2 = [3, 2, 1];

type F1 = First<arr1>; // 'a'
type F2 = First<arr2>; //  3
```

我们可以通过infer进行推断，把第一个元素和其他元素分开，再连成一个数组就好。

```typescript
type First<T extends any[]> = T extends [infer F, ...infer R] ? F : never;
```

当然，其实也可以用`T[K]`，使用方括号运算符

```typescript
type First<T extends any[]> = T extends [] ? never : T[0];
```

`T[0]`其实就是获取第0个位置上元素的类型，这里判断`T`和一个空元组的兼容性，也就是T不是一个空元组，那就得到第0个位置上元素的类型。

其实还能有下面的写法：

```typescript
type First<T extends any[]> = T['length'] extends 0 ? never : T[0];
```

`T['length']`可以获取length属性的类型，其实也就是数组长度，不是0的话，得到第0个位置上元素的类型

```typescript
type ArrayLength<T extends any[]> = T['length'];

type L1 = ArrayLength<arr1>; // 3
```

继续，交换元组两个位置上的类型

```typescript
type Swap<T extends any[]> = T extends [infer A, infer B] ? [B, A] : T;

type S1 = Swap<[1, 2]>; // 符合元组结构，首尾元素替换[2, 1]
type S2 = Swap<[1,2,3,4]>; // 不符合元组结构，直接返回原数组[1,2,3,4]
```

当然，如果你希望无论如何数组的首位都进行交换，一样简单，加上\*\*`...`操作符\*\*即可

```typescript
type Swap<T extends any[]> = T extends [infer A, ...infer Rest ,infer B] ? [B,...Rest, A] : T;
```

同样，函数也能进行推断

```typescript
type GetReturnType<T> = T extends (...args: any[]) => infer R 
  ? R
  : never;

// string 
type A = GetReturnType<() => string>
// void
type B = GetReturnType<(n: number) => void>
// number
type C = GetReturnType<() => number>
```

`GetReturnType`实际上是[`ReturnType<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#returntypetype)的具体实现

## 模板字符串类型

TS 字符串模板类型的写法跟 JS 模板字符串非常类似

```typescript
type World = 'world';
type Greeting = `hello ${World}`;
```

除了前面的 `type` 跟 `JS` 不一样之外，后面就是一模一样了，通过 `${}` 包裹，里面可以直接传入类型变量，使用变量的模板字符串可以实现你意想不到的效果。

```typescript
type Direction = "left" | "right" | "top" | "bottom";
type BoxName = "padding" | "margin" | "border";
type BoxModel = `${BoxName}-${Direction}`;
```

使用模板字符串，联合类型会被挨个组合到模板中，最后轻松的生成一个包含各种组合的联合类型

使用对象也能处理一些更多的内容：

```typescript
const person = {
  firstName: "John",
  lastName: "Doe",
  age: 30,
};

type PersonKeys = keyof typeof person;

type EventPersonChange = `${PersonKeys}Changed`;

// 泛型处理
// keyof T 默认会认为对象的键有string|number|symbol
// keyof T & string 相当于 (string|number|symbol) & string ---> string
type EventObjectChange<T> = `${keyof T & string}Changed`;

type P = EventObjectChange<typeof person>;
                                                    
```

加入映射类型：

```typescript
type A = {
  foo: number;
  bar: number;
};

type B = {
  [K in keyof A as `${K}ID`]: number;
};

// 等同于
// type B = {
//   fooID: number;
//   barID: number;
// }  
```

但是如果想做的通用一点，也就是和泛型结合，会遇到问题：

```typescript
// 结合泛型使用，由于keyof T得到的是一个联合类型，不能直接用于模板字符串拼接
// 需要使用 交叉类型 &，去掉其他类型，只保留字符串类型
type AddID<T> = {
  [K in keyof T as `${K & string}ID`]: number;
};

type D = AddID<A>;
```

Typescript官方也提供了很多内置的字符串工具[Intrinsic String Manipulation Types](https://www.typescriptlang.org/docs/handbook/utility-types.html#intrinsic-string-manipulation-types)，根据名字大概也能猜测出意思

```typescript
type World = 'world';
type Greeting = `hello ${World}`;

type UpperCaseGreeting = Uppercase<Greeting>; // `HELLO ${Uppercase<World>}`;
// type Greeting = "HELLO WORLD"

type LowerCaseGreeting = Lowercase<Greeting>;
// type LowerCaseGreeting = "hello world"

type CapitalizeGreeting = Capitalize<LowerCaseGreeting>;
// type CapitalizeGreeting = "Hello world"

type UnUpperCaseGreeting = Uncapitalize<UpperCaseGreeting>;
// type CapitalizeGreeting = "hELLO WORLD"
```

这还仅仅是字符串模板的初级使用，结合这泛型编程，可以玩出很多花样

比如提供一个对象字面量类型，通过字符串模板直接得到Getter和Setter类型

```typescript
type User = { name: string; age: number; address: string };

type AddGetter<T> = {
  [K in keyof T as `get${Capitalize<K & string>}`]: () => T[K];
}

type AddSetter<T> = {
  [K in keyof T as `set${Capitalize<K & string>}`]: (arg: T[K]) => void;
}

type UserGetter = AddGetter<User>;
type UserSetter = AddSetter<User>;
```

还可以处理的更通用一些：

```typescript
type ObjectWithGetterSetter<T extends object> = T & AddGetter<T> & AddSetter<T>;

type UserWithGetterSetter = ObjectWithGetterSetter<User>;

let p: UserWithGetterSetter = {
  name: "jack",
  age: 20,
  address: "北京",
  getName() {
    return this.name;
  },
  getAge() {
    return this.age;
  },
  getAddress() {
    return this.address;
  },
  setName(name: string) {
    this.name = name;
  },
  setAge(age: number) {
    this.age = age;
  },
  setAddress(address: string) {
    this.address = address;
  }
}
```

## 递归复用

现在有这么一个需求，需要将字符串字面量类型中的每个值类型取出，组成联合类型，类型于：

```typescript
type A = "12345"
转变为
type B = "1" | "2" | "3" | "4" | "5" 
```

如果字符串字符串长度不变，那我们可以直接使用`infer`进行类型推断

```typescript
type A = "12345"

type StringToUnion<S extends string> =
  S extends `${infer One}${infer Two}${infer Three}${infer Four}${infer Five}`
  ? One | Two | Three | Four | Five
  : never;

type B = StringToUnion<A>
```

但是这仅仅才5个字符串，如果字符串较多的话，不是要`infer`推断一堆类型，比如来个九字真言，难道要`infer9`次？

```typescript
type A = "临兵斗者皆阵列前行"
```

这个时候我们就可以使用递归复用：**当处理数量较多的类型的时候，可以只处理一个类型，然后递归的调用自身处理下一个类型，直到结束条件**

```typescript
type NineMantra = "临兵斗者皆阵列前行"

type StringToUnion<S extends string> =
  S extends `${infer One}${infer Rest}`
  ? One | StringToUnion<Rest>
  : never;

type NineMantraUnion = StringToUnion<NineMantra>
```

和字符串字面量类型很类似的，如果一个数组要做一些类似的类型处理，那一样可以递归，比如，我们要把数组中的元素类型倒序

```typescript
type ReverseArr<T extends any[]> = 
  T extends [infer One, infer Two, infer Three, infer Four, infer Five]
  ? [Five, Four, Three, Two, One]
  : never;

type Reversed = ReverseArr<[1, 2, 3, 4, 5]> // [5, 4, 3, 2, 1]
```

同样，我们使用递归复用：

```typescript
type ReverseArr<T extends any[]> = 
  T extends [infer One, ...infer Rest]
  ? [...ReverseArr<Rest>, One]
  : T; // 注意结束之后返回的是数组

type Reversed = ReverseArr<[1, 2, 3, 4, 5]> // [5, 4, 3, 2, 1]
```

再来一个，比如，我们现在通过编写一个类型工具，获取一个字符串字面量类型的长度

```typescript
type S = LengthOfString<"12345">; // 5
```

我们可以思考，之前我们讲过数组类型是不是可以获取长度，通过T\['length']，那我们能不能把字符串类型转成数组类型呢？完全可以，通过infer推断和递归复用：

```typescript
type LengthOfString<
  S extends string,
  T extends string[] = []
> = S extends `${infer F}${infer R}`
  ? LengthOfString<R, [...T, F]>
  : T['length'];

type S = LengthOfString<"12345">;
```

通过递归复用，还能实现对索引映射类型的深递归，比如。我们希望将一个层级较深的对象类型全部属性转为`readonly`只读

```typescript
type User = {
  id: number,
  name: string,
  address: {
    province: string,
    city: {
      name: string
      street: string
    }
  }
}
```

如果我们使用之前写的MyReadonly处理,仅仅只会把第一个层级的属性转变为`readonly`

```typescript
type MyReadonly<T> = {
  readonly [key in keyof T]: T[key]
}

type ReadonlyUser = MyReadonly<User>
```

这里我们简单使用递归就能实现想要的效果

```typescript
type DeepReadonly<T extends Record<string, any>> =
  {
    readonly [K in keyof T]: T[K] extends Record<string, any> ? DeepReadonly<T[K]> : T[K]
  }

type ReadonlyUser = DeepReadonly<User>
```

不过这样不好看到最后转换的效果，因为TS为了保证性能，并不会做深层的计算。

有一个比较实用的类型体操技能，就是在比较复杂的，特别是需要递归计算的类型体操计算外，包裹一层代码：

```typescript
T extends any ?
具体类型体操代码 
: never
```

这样我们就可以看到最后计算完成的效果，比如把上面的代码换成:

```typescript
type DeepReadonly<T extends Record<string, any>> =
  T extends any ?
  {
    readonly [K in keyof T]: T[K] extends Record<string, any> ? DeepReadonly<T[K]> : T[K]
  }
  : never

type ReadonlyUser = DeepReadonly<User> //现在可以看到全部计算完成的类型效果
```

## 分发逆变推断

根据函数的型变，可以做出一些比较复杂的类型体操变化

实现高级工具类型函数：联合类型转为交叉类型

```typescript
type I = UnionToIntersection<{ id: 1 } | { name: "jack" } | { sex: "男" }>; 
// { id: 1 } & { name: "jack" } & { sex: "男" }
```

在所有类型转换中，联合转交叉可以说是比较有难度的了

核心在于其他类型都有比较简单的遍历方法，比如元组的 `T extends [infer F, ...infer R]`，对象的 `[P in keyof T]: T[P]`，还有字符串的遍历套路，在这些类型中，转交叉其实非常简单。这里以元组为例：

```typescript
type TupleToIntersection<T extends any[]> =
  // 递归复用遍历
  T extends [infer F, ...infer R]
    ? // 元素交叉即可
      F & TupleToIntersection<R>
    : unknown;  // any & unknown = any 所以当 T 为空时，返回 unknown不影响结果

// MyType = {id: 1} & {name: 'jack'}
type MyType = TupleToIntersection<[{ id: 1 }, { name: 'jack' }]>;
```

但是对联合类型就麻烦了，因为我们无法把联合类型一个一个拉出来进行遍历，联合类型只有分布式(分发)特性。但是分发特性也是从一个联合类型返回一个新的联合类型，并不能转成交叉类型。

那么这个题，可以通过利用联合类型的`分布式特性` + `逆变特性` + `infer类型推断`实现这个效果

```typescript
type UnionToIntersection<U> =
  // 利用分发特性生成 
  // (arg: { id: 1 }) => any | 
  // (arg: { name: "jack" }) => any | 
  // (arg: { sex: "男" }) => any
  (U extends any ? (arg: U) => any : never) extends (arg: infer P) => any
    ? P // 利用逆变特性，P = { id: 1 } & { name: "jack" } & { sex: "男" }
    : never;
```

函数参数逆变的特性不知道大家有没有忘记：

```typescript
type C = { id: 1, name: "jack", sex: "男" } extends { id: 1 } ? 1 : 2; // 1

type D = ((arg: { id: 1 } ) => any) extends 
	((arg: { id: 1, name: "jack", sex: "男" }) => any) 
	? 1 : 2;  //1
```

# 类和接口

## 面向对象的理解

首先，面向对象程序设计（Object Oriented Programming，OOP）是**一种计算机编程架构**。

> **OOP特点** = **封装** + **继承** + **多态**，OOP达到了软件工程的三个主要目标：**重用性**、**灵活性**和**扩展性**
>
> 面向对象使得软件的开发方法与过程尽可能接近人类认识世界、解决现实问题的方法和过程

> 人总喜欢把我们已知的，或者未知的事务分类，好人？坏人？人？动物？
>
> 因为这样归类，给一个具体对象打上标签之后方便我们记忆，甚至是扩展记忆的连贯性。
>
> 虽然说有时候具有很强的主观性，但不可否认，这是我们人类最容易记忆的方式。

所以，当我们的程序越来越复杂的时候，就需要一种可读性，可理解性更强，更适合人类的程序设计方式。那就是面向对象。所以在互联网行业，很多流行的后端语言都是面向对象的，比如java，c#等等，因为涉及的业务复杂，为了在这个纷繁复杂的程序业务世界中，找到最清楚的脉络，那就是像我们人类认知世界一样，把各个内容分类，打上标签。

所以面向对象中所说的类，就是对具有相似属性，相似行为的内容进行代码的归类。无非也就是为了开发者记忆，阅读和扩展。

> 以类型系统的角度来看：一个类，其实就是创建了一种新的数据结构类型。所以一个类，就是一个类型

在ES6之前，传统的JavaScript程序使用构造函数来创建类，基于原型的效果来实现继承。但是这样就让函数有了二义性，简单来说一个构造函数，既能表示是一个函数，也能表示是一个构造函数(类)，虽然之前一直约定俗成的默认只要函数名首字母大写就是构造函数，但是却一直没有语法层面的区分，所以ES6之后加上了class和箭头函数，专门用来区分类和一般函数。

## 访问修饰符

类的主要结构，无非就是**属性、构造函数、方法、存取器、访问修饰符、装饰器**，在typescript中，我们在需要的部分加上类型标注就行了

**属性的类型标识类似于变量，而构造函数、方法、存取器的类型标注其实就是函数**：

```typescript
// TS中类的主要结构：属性、构造函数、方法、存取器、访问修饰符、装饰器
// 属性类似于变量，加上相关类型标注，当然也能通过值的类型进行类型推导
// 构造函数、方法、存取器类似于函数，加上参数的类型与返回类型

// 访问修饰符：可以修饰属性和方法
// public（默认）: 可以在类、类的子类中，以及类和子类的实例对象访问
// protected: 仅能在类和子类中访问
// private: 仅能在类的内部被访问到
// # ES2022新特性，私有属性和方法
/*
class Animal{
  public name: string;
  protected color: string;
  private _age: number;
  #type: string;
  constructor(name: string, color:string, _age: number, type:string) { 
    this.name = name;
    this.color = color;
    this._age = _age;
    this.#type = type;
  }

  show() { 
    console.log(this.name, this.color, this._age)
  }
}
*/
class Animal{
  
  #type: string;
  constructor(
    public name: string,
    protected color: string,
    private _age: number,
    type: string) { 
    this.#type = type;
  }

  show() { 
    console.log(this.name, this.color, this._age)
  }
}

class Cat extends Animal{
  info() { 
    // 父类中public修饰的属性和方法在子类中都能访问
    console.log(this.name)
    this.show();
    // 父类中protected修饰的属性和方法在子类中都能访问
    console.log(this.name)
    this.show();

    // 父类中private修饰的属性和方法在子类中 不能访问
    // console.log(this._age);
  }
}


const a = new Animal("小白", "白色", 3, 'Dog');
console.log(a.name);
a.show();
// console.log(a.color);
// console.log(a._age);

const c = new Cat("小猫", "花色", 2, 'Cat');
console.log(c.name);
c.info();
```

> **注意1：**`"strict": true`会默认开启`"strictPropertyInitialization":true`,也就是属性必须初始化，如果希望关闭这个特性，单独设置`"strictPropertyInitialization":false`即可

*   `public`：在**类、类的实例、子类**中都能被访问。
*   `protected`：仅能在**类与子类中**被访问。
*   `private`：仅能在**类的内部**被访问。
*   `#`：仅能在**类的内部**被访问。ES2022新特性

需要注意的有两个地方：

1、`private`实际是typescript的访问修饰符，因此在转换为js代码之后，实际上是会消失的

2、私有字段`#`实际是ES2022中被正式采纳的标准

3、如果不添加任何访问修饰符，**默认`public`**，我们一般不会为构造函数添加修饰符，保持默认即可。

上面构造函数的写法还是略显麻烦，我们其实可以简写：

```typescript
class Animal { 
  #type: 'cat' | 'dog';
  constructor(public name: string, public color: string, private _age: number, type: 'cat' | 'dog') {
    this.#type = type;
  }
  ......
}
```

> 用 `#` 标记的私有字段，目前还不能以类似于 `public` 和 `private` 修饰符的构造函数参数简写形式声明

## 存取器(访问器)属性

访问器属性的写法几乎和JS一样，大家只需要注意一些小细节就行了

```typescript
class Animal {
  public name: string;
  protected color: string;
  private _age: number;
  #type: string;
  constructor(name: string, color: string, _age: number, type: string) {
    this.name = name;
    this.color = color;
    this._age = _age;
    this.#type = type;
  }

  get age() {
    return this._age;
  }

  set age(value: number) {
    if (value < 0 || value > 150) throw new Error("年龄不符合规范...");
    this._age = value;
  }

  get type(): string {
    return this.#type;
  }

  set type(value: "Cat" | "Dog") {
    this.#type = value;
  }

  show() {
    console.log(this.name, this.color, this._age);
  }
}

/* class Animal{
  
  #type: string;
  constructor(
    public name: string,
    protected color: string,
    private _age: number,
    type: string) { 
    this.#type = type;
  }

  show() { 
    console.log(this.name, this.color, this._age)
  }
} */

class Cat extends Animal {
  info() {
    // 父类中public修饰的属性和方法在子类中都能访问
    console.log(this.name);
    this.show();
    // 父类中protected修饰的属性和方法在子类中都能访问
    console.log(this.name);
    this.show();

    // 父类中private修饰的属性和方法在子类中 不能访问
    // console.log(this._age);
  }
}

const a = new Animal("小白", "白色", 3, "Dog");
console.log(a.name);
a.show();
a.age = -1;
a.type = "Cat";

// console.log(a.color);
// console.log(a._age);

const c = new Cat("小猫", "花色", 2, "Cat");
console.log(c.name);
c.info();

```

访问器属性 如果有set，那么默认get返回具体的类型。

所以本身可选属性这种写法和访问器属性get,set一起写就有逻辑上的冲突。

```typescript
class Animal { 
  private _age?: number;
  // ......其他省略
  get age() {
    return this._age;
  }
  set age(value:number) {
    if (value < 0) throw new Error('年龄不能为负数')
    this._age = value;
  }
}
```

上面的代码就会直接报错：

```shell
不能将类型“number | undefined”分配给类型“number”。
不能将类型“undefined”分配给类型“number”。ts(2322)
```

**修改方式一：当然就是**去掉`private _age: number;`的可选属性，因为这本来就是和访问器属性冲突

**修改方式二：** **删除set属性访问器**，如果set不是必要的，去掉set，当然也能避免这种逻辑冲突

**修改方式三：** **在get方法中加入对`undefined`的判断**

```typescript
get age() {
  if(this._age === undefined) throw new Error('年龄未知')
  return this._age;
}
```

**修改方式四：非空断言**

```typescript
get age() {
  return this._age!;
}
```

**修改方式五：**

一般我们都会默认打开`tsconfig.json`的配置属性`"strict": true`，`"strictNullChecks": true`当然也随之开启。既然上面报错**不能将类型“undefined”分配给类型“number”**，其实就是因为把`undefined`作为了单独类型严格检查，当然不能赋值给`number`类型。如果不把`undefined`和`null`作为单独的类型严格检查，当然也就不会报这种错误了。`"strictNullChecks": fasle`即可。不过一般不建议随便修改工程配置项

## 静态成员

在typescript中，你可以使用static关键字来表示一个成员为静态成员

```typescript
class Animal { 
  
  // 静态属性
  static kingdom = "Animal"; 

  // 静态方法
  static showKingdom(): string {
    console.log(Animal.kingdom);
    console.log(this.kingdom);
    return `The kingdom is ${Animal.kingdom}.`;
  }
  ......
}
const s = Animal.showKingdom();
console.log(s)  
```

在静态方法中虽然也能使用this，但是静态方法中的`this` 指的不是类的实例，而是类本身。这意味着在静态方法内部，`this` 指向的是类的构造函数，而不是类的实例。

其实如果我们把target降低到ES5以下(**注意**：降低target，如果没有lib的话，默认支持的语法同样也会降级，`#`这种写法肯定就不支持了)，观察编译之后的js文件，你就会发现**静态成员直接被挂载在函数体上**，而**实例成员挂载在原型上**

```typescript
// 静态方法
Animal.showKingdom = function () {
  console.log(Animal.kingdom);
  console.log(this.kingdom);
  return "The kingdom is ".concat(Animal.kingdom);
};
// 实例方法
Animal.prototype.show = function () {
  console.log(this.name, this.color, this._age);
};
```

## 继承

有面向对象，那么肯定就有继承，和JavaScript一样，使用`extends`关键字来实现继承，当然类的继承还是具有单根性的特点

```typescript
class Father { 
  constructor(public name: string) { }
  info(): void { 
    console.log('Father Info');
  }
}

class Child extends Father { 
  constructor(public name: string, public age: number) { 
    super(name);
  }
  override info(): string {
    console.log("Child Info");
    super.info();
    return "";
  }
}
```

父类和子类的概念相信大家已经不在陌生了，上面主要用到了几个关键字`extends`，`super`和`override`

\*\*`super`：\*\*在构造方法中调用使用`super()`,而且这种写法只能在构造方法中使用，如果子类有构造方法，那么必须调用`super()`,无论构造方法有没有参数，这样才可以把父子关系连接起来。不用担心你会忘记，你不写的话会报错！

在一般方法中调用使用`super.xxx()`的形式，表示调用的是父类的方法，特别是在子类重写父类的方法中（子类方法和父类方法同名的情况，其实就是覆盖父类的同名方法），这样可以很明显的区分调用的是父类的方法还是子类的方法。**super只能调用父类的方法，不能访问父类的属性**

**`override`：** Typescript4.x新增的关键字，这是一个提醒关键字。使用`override`修饰的方法就表明该方法就是一个重写的覆盖父类的方法。如果子类中的方法没有在父类中出现过，那么不能使用`override`

## this返回类型

this可以用作值，也能用作类型。

比如我们现在要做一个ES6的`Set`数据结构的简化版：

```typescript
class SimpleSet {
  // 设置为元素设置为Map类型可以方便的使用内置的方法，我们不用重复造轮子
  // Map类型也便于扩展
  // 仅仅只关心键，值不关心，设置为boolean类型
  private elements: Map<number, boolean>;

  constructor() {
    this.elements = new Map<number, boolean>();
  }

  add(element: number): SimpleSet {
    this.elements.set(element, true);
    return this; // 链式调用
  }

  has(element: number): boolean {
    return this.elements.has(element);
  }

  delete(element: number): boolean {
    return this.elements.delete(element);
  }

  values(): number[] {
    return Array.from(this.elements.keys());
  }
}

// 示例使用
const mySet = new SimpleSet();

mySet.add(1).add(2).add(3); // 链式调用

console.log(mySet.values()); // 输出: [1, 2, 3]

mySet.delete(2);
console.log(mySet.values()); // 输出: [1, 3]
```

其他都没有什么问题，但是如果我们还有一个子类，子类可能需要处理其他的内容。

```typescript
class MutableSet extends SimpleSet {
  show() { 
    console.log('MutableSet show')
  }
}
```

乍一看没啥问题，但是我们如果再此调用add方法，就能看到具体的一些区别了

```typescript
const mySet = new MutableSet();

mySet.add(1).add(2).add(3).show(); // add方法返回的是SimpleSet,根本调用不到show方法
```

所以，为了保证子类的this返回正确，只能重写覆盖父类的add方法，目的仅仅就只是为了改写返回的对象类型

```typescript
class MutableSet extends SimpleSet {
  add(element: number): MutableSet {
    super.add(element);
    return this;
  }
  show() { 
    console.log('MutableSet show')
  }
}
```

其实，我们可以用一个简单的办法就能解决，在父类中，add方法的返回类型直接定义为`this`

```typescript
// 父类
class SimpleSet {
  add(element: number): this {
    this.elements.set(element, true);
    return this; // 链式调用
  }
	......
}

// 子类  
class MutableSet extends SimpleSet {
  show() { 
    console.log('MutableSet show')
  }
}

// 示例使用
const mySet = new MutableSet();
mySet.add(1).add(2).add(3).show();  
```

## 类的泛型支持

同样，类也是支持泛型的，上面的SimpleSet我们基本上限定了只能了数字类型，我们应该使用泛型，到时候传递的是什么类型，SimpleSet中保存的就应该是什么类型

```typescript
class SimpleSet<T> {
  private elements: Map<T, boolean>;

  constructor(initialElements: T[] = []) {
    this.elements = new Map<T, boolean>();
    initialElements.forEach(element => this.add(element));
  }

  add(element: T): this {
    this.elements.set(element, true);
    return this; 
  }

  has(element: T): boolean {
    return this.elements.has(element);
  }

  delete(element: T): boolean {
    return this.elements.delete(element);
  }

  values(): T[] {
    return Array.from(this.elements.keys());
  }

  static of<E>(...elements: E[]): SimpleSet<E> {
    const set = new SimpleSet<E>();
    elements.forEach(element => set.add(element));
    return set;
  }
}

const mySet = new SimpleSet<number>();
mySet.add(1).add(2).add(3).add(4)
console.log(mySet)

const mySet2 = new SimpleSet(["a","b","c"]);
console.log(mySet2)

const mySet3 = SimpleSet.of(100, 200, 300);
console.log(mySet3.values()); // 输出: [100, 200, 300]
```

很明显，在声明类是绑定的泛型`T`，在每个实例方法和实例属性中都可以使用。

在构造函数中加上了参数，这样在new对象的时候，可以传入对应的类型，typescript可以进行类型推导，否则默认类型推导是`unknown`

新增了一个静态方法of，注意在**静态方法中不能访问类的泛型**。毕竟是直接通过类型调用的，所以必须要自己重新声明泛型参数

## 有关`this`的类型体操

### [`ThisType<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html)

`ThisType<Type>` 可以让`Type`充当上下文类型的标记[`this`](https://www.typescriptlang.org/docs/handbook/functions.html#this)

```typescript
type ObjectDescriptor<D, M> = {
  data?: D;
  methods?: M & ThisType<D & M>; // Type of 'this' in methods is D & M
};
 
function makeObject<D, M>(desc: ObjectDescriptor<D, M>): D & M {
  let data: object = desc.data || {};
  let methods: object = desc.methods || {};
  return { ...data, ...methods } as D & M;
}
 
let obj = makeObject({
  data: { x: 0, y: 0 },
  methods: {
    moveBy(dx: number, dy: number) {
      this.x += dx; // Strongly typed this
      this.y += dy; // Strongly typed this
    },
  },
});
 
obj.x = 10;
obj.y = 20;
obj.moveBy(5, 5);
```

如果你觉得这个例子比较复杂，简单一点你可能更容易理解：

```typescript
type Foo = {
  foo: () => number
} & ThisType<{
  a: number,
  b: number
}>

const f: Foo = {
  foo() { 
    return this.a + this.b
  }
}
```

```typescript
type Bar = {
  a: number;
  b: number;
}
type Foo = {
  // bar: () => Bar;
  foo: () => number;
} & ThisType<Bar>

const foo: Foo = {
  // bar: () => ({
  //   a: 10,
  //   b: 20,
  // }),
  foo() { 
    return this.a + this.b
  }
}
```

### [SimpleVue](https://typehero.dev/challenge/simple-vue)

实现类似 Vue 的类型支持的简化版本。

其实就是实现Vue中的` data`，`computed`和`methods`的类型标注

如果你没有写过Vue也无所谓，简单来说，遵循下面的规则：

*   `data`是一个简单的函数，它返回一个提供上下文`this`的对象，但是你无法在`data`中获取其他的计算属性或方法。而且在`data`中也不能访问`this`对象

*   `computed`是一个对象，将`this`作为上下文的函数的对象，进行一些计算并返回结果。在computed中可以访问`data`中的属性与`computed`自身的函数。并且在调用的时候只能使用属性的调用方式，不能用函数的调用方式

*   `methods`是一个对象，其上下文也为`this`。函数中可以访问`data`，`computed`以及其他`methods`中的暴露的字段。 `computed`与`methods`的不同之处在于`methods`在上下文中按原样暴露为函数。

这个题看起来很难，实际上非常简单：

只需要掌握四个关键知识点即可：

1.函数中声明this

2.ThisType工具的使用

3.映射类型重映射

4.infer推断

```typescript
declare function SimpleVue<D,C,M>(options: {
	data:(this:void) => D,
	computed: C & ThisType<D>,
	methods: M & ThisType<D & getComputed<C> & M>
}): any

type getComputed<T> = {
	readonly [P in keyof T] : T[P] extends (...args:any[]) => infer R ? R : never
}
```

### 实现可链接选项

这是TS类型体操中的一个挑战[Chainable options](https://typehero.dev/challenge/chainable-options)

```typescript
declare const config: Chainable;

const result = config
  .option('foo', 123)
  .option('name', 'type-challenges')
  .option('bar', { value: 'Hello World' })
  .get();

// 期望 result 的类型是：
interface Result {
  foo: number;
  name: string;
  bar: {
    value: string;
  };
}
```

简单来说，就是每次option链式调用的函数会将属性添加到对象中，而且属性名不能重复，如果重复了就取后面那一次的属性和值的类型

一开始我们这样思考，option每次返回的类型肯定是之前的T类型与option调用之后的对象字面量类型的交叉

```typescript
type Chainable<T={}> = {
  option<K extends string, V>(key: K, value: V): Chainable<T & {[P in K]:V}>
  get(): T
}
```

然后如果出现同名的key，将其排除

```typescript
type Chainable<T={}> = {
  option<K extends string, V>(key: Exclude<K, keyof T>, value: V): Chainable<T & {[P in K]:V}>
  get(): T
}
```

最后，每次返回的T，应该忽略当然的K，当然如果没有同名的就没有任何影响，如果出现同名的才会触发

```typescript
type Chainable<T={}> = {
  option<K extends string, V>(key: Exclude<K, keyof T>, value: V): Chainable<Omit<T,K> & {[P in K]:V}>
  get(): T
}
```

## 抽象类

面向对象中还有一个概念：**抽象类**。抽象类是对类结构与方法的抽象。

**面向对象的三大特征: 封装 继承 多态**

关于后端语言对于多态的理解：

多态是同一个行为具有多个不同表现形式或形态的能力

### 多态存在的三个必要条件

*   继承
*   重写
*   父类引用指向子类对象：**Parent p = new Child();**

![image-20240305122653738](./assets/image-20240305122653738.png)

后端java伪代码实现：

```typescript
abstract class Shape{
	abstract void draw();
}
class Circle extends Shape{
	void draw(){
		System.out.println("Circle")
	}
}

class Triangle extends Shape{
	void draw(){
		System.out.println("Triangle")
	}
}

class Square extends Shape{
	void draw(){
		System.out.println("Square")
	}
}

// 后端的多态
// 继承
// 重写
// 父类引用指向子类对象
Shape s = new Square();
s.draw();
```

### TS中抽象类的语法

```typescript
abstract class Foo {
  abstract name: string;
  abstract get nameGetter(): string;
  abstract method(name: string): string;
  static info(): void {
    console.log('Foo Info');
  }
}
```

注意，抽象类中的成员也需要使用 `abstract` 关键字才能被视为抽象类成员，反过来，如果一个类中有`abstract`修饰成员，那么必须在抽象类中

如果抽象类中全部是抽象成员，抽象方法或者静态方法，子类可以使用`implements`实现，当然也可以使用`extends`

```typescript
class Baz implements Foo {
  name = 'baz';
  get nameGetter(): string {
    return this.name;
  }
  method(name: string): string {
    return name;
  }
}
```

当然最关键的，**抽象类并不能被实例化**，抽象类出现的目的就是为了程序架构而生的，抽象类中全部都是抽象的方法，所以也没有实例化的必要。

```typescript
const f = new Foo(); // error 无法创建抽象类实例
```

如果抽象方法中，有实例方法，那么子类必须要使用`extends`继承

```typescript
abstract class Foo {
  abstract name: string;
  abstract get nameGetter(): string;
  abstract method(name: string): string
  static info(): void {
    console.log('Foo Info');
  }
  foo() { 
    console.log('foo')
  }
}

class Baz extends Foo {
  name = 'baz';
  get nameGetter(): string {
    return this.name;
  }
  method(name: string): string {
    return name;
  }
}
const baz = new Baz();
const b = baz.method("hello");
console.log(b)
baz.foo();
```

其实道理很简单，当抽象类中编译之后其实在js（ES6）中还是一个普通的class类，全是抽象的，其实相当于什么都没有，这个实现关系只存在于TS中，所以使用`implements`还是`extends`都没有关系，对编译之后的js文件都没有影响。

但是如果抽象类中有具体的方法了，编译之后的js文件的class类中是有内容的，所以必须要使用`extends`

如果一个类中，并没有全部实现抽象类的抽象方法，那么这个类也必须是抽象的。

```typescript
abstract class Foo {
  abstract name: string;
  abstract get nameGetter(): string;
  abstract method(name: string): string;
  static info(): void {
    console.log('Foo Info');
  }
}

abstract class Baz extends Foo {
  // name = 'baz';
  // get nameGetter(): string {
  //   return this.name;
  // }
  method(name: string): string {
    return name;
  }
}

class bar extends Baz {
  name = 'bar';
  get nameGetter(): string {
    return this.name;
  }
  method(name: string): string {
    return name;
  }
}
```

## 接口

面向对象中，另外一个非常重要的概念当然就是接口，按照面向对象的说法来说，接口是比抽象类还要抽象的概念，在接口中就只能有抽象的方法和属性，相当于就只能声明结构，不能有具体的实现。

比如上面的代码，我们改为interface实现：

```typescript
interface Foo {
  name: string;
  get nameGetter(): string;
  method(name: string): string
}

interface Bar {
  show(addr: string): string
}

class Baz implements Foo, Bar {
  name = 'baz';
  get nameGetter(): string {
    return this.name;
  }
  method(name: string): string {
    return name;
  }
  show(addr: string): string {
    return addr;
  }
}
```

在面向对象的语法特性中，接口主要是几点点：

1、类和接口的实现使用`implements`关键字

2、可以多实现

3、在接口中不能使用访问修饰符

4、接口和接口之间使用extends继承，而且可以多继承

其实通过编译之后，你会发现，抽象类至少还有一个空的类在那里，而`interface`的声明在编译之后的js文件夹中就直接删掉了

在我们不考虑面向对象这些特性的时候，纯前端程序员在使用接口的时候，是直接和类型别名`type`进行类比的。虽然继承，实现等也是表示类型关系。但是对于初学者来说，当我们需要一种类型的时候，用`interface`或者类型别名`type`来表示一种类型结构，可以减少很多心智负担。

```typescript
interface User{
  readonly id: number
  name: string
  show: (addr: string) => void
}
// 对比类型别名的声明
type Person = {
  readonly id: number
  name: string
  show: (addr: string) => void
}

const u: User = {
  id: 1,
  name: 'ruby',
  show(addr: string): void {
    console.log(addr)
  }
}
u.id = 2; // error
```

### 声明合并

interface还有一种很重要的特性就是声明合并，就是typescript自动的把多个同名的`interface`接口声明组合在一起，当然这个特性不单单是接口有，枚举和namespace命名空间也有

```typescript
interface User{
  readonly id: number
  name: string
  show: (addr: string) => void
}
interface User { 
  age: number
}

const u: User = {
  id: 1,
  name: 'ruby',
  show(addr: string): void {
    console.log(addr)
  },
  age: 13
}
```

> 注意：虽然可以合并，但是并不能有冲突，如果**出现键同名但是值不同类型的情况会报错**

```typescript
interface User{
  readonly id: number
  name: string
  show: (addr: string) => void
  age: string
}
interface User { 
  age: number // error
}
```

当然，接口和接口，接口和类型别名之间也能有继承关系，使用`extends`关键字。接口要继承类型别名，类型别名代码的类型应该是一个结构类型

```typescript
interface User { 
  id: number
  name: string
}

interface Person extends User{
  age: number
}

type Action = {
  type: string
  get(): string
  set(v: string): void
}

interface Person extends Action { 
  sex: "男" | "女"
}

const p: Person = {
  id: 1,
  age: 13,
  name: 'ruby',
  sex: "男",
  type: 'person',
  get(): string {
    return 'hello'
  },
  set(v: string): void {
    console.log(v)
  }
}
```

其实反过来，我们用type来实现也行：

```typescript
type PA = Person & Action & { sex: "男" | "女" }

const p: PA = {
  id: 1,
  age: 13,
  name: 'ruby',
  sex: "男",
  type: 'person',
  get(): string {
    return 'hello'
  },
  set(v: string): void {
    console.log(v)
  }
}
```

## 接口与类型别名的区别

这是一道在笔面试中经常出现的TS问题。当然你可以像背八股文一样，如下面这样回答：

*   在对象结构扩展情况下，interface 使用 extends 关键字，而 type 使用交叉类型（`&`）。
*   同名的 interface 会声明合并，当然需要兼容原接口的结构。
*   interface 与 type 都可以描述对象类型、函数类型、Class 类型，但 interface 无法像 type 那样表达基本数据类型、元组、联合类型等等。

关于这个问题，最好从基本的面向对象的区分来入手回答才能更加形象具体

首先，接口本来就是面向对象中出现的名字，其目的就是对事务或者行为抽象的总结提取。因此，接口本来就是用来描述某一个结构的。所以对于对象结构的扩展，**接口使用的是`extends`专属于面向对象的关键字**。而类型别名仅仅代码一个字面量的别名而已。和面向对象是没有任何实际意义上的关联的，**类型别名只是人为的使用了交叉运算符`&`来模拟了继承的关系，实现对象结构扩展**

其次，接口是面向对象的处理，因此在接口中，我们只能使用结构类型。而类型别名可以是任何类型，可以是基础类型，可以是函数，对象结构， **接口 无法像 类型别名 直接那样表达基础类型和元祖类型**

正是由于面向对象，对于**接口的声明就应该是抽象的描述，而不应该有复杂的类型逻辑运算，因此接口不能表达联合类型(交叉类型可以通过继承实现)，也不应该在接口中去处理类型逻辑**。类型别名则没有这些烦恼，因此如果要做**类型运算首选的当然是类型别名**

**面向对象是对结构的设计，因此对于架构的考虑，接口可能需要对外公布的，所以接口有声明合并的特性**。如果我们设计第三方库，有些类型需要考虑到使用者是否需要扩展，那么我们可以声明成接口。当然，如果不需要的话，直接就是类型别名了

### 接口与索引签名(映射)所引发的问题

但是接口的声明合并会引发一个可大可小的问题，稍微不注意，会给我们开发留下坑，要说明这个问题，我们一层层的来剖析，首先看下面的问题：

```typescript
type Params = {   
  id: string
}

// interface Params { 
//   id: string
// }

let p: Params = { id: '1' };
type A = typeof p
```

当时**类型别名Params**的时候，`type A = typeof p`能够很清楚的看到，类型就是字面量`{id:'1'}`，但是当换成**接口Params**的时候，`type A = typeof p`只能看到类型是Params类型，大家有没有思考过这个问题呢？

![image-20240119195348537](./assets/image-20240119195348537.png)

这是因为，设置类型别名之后，VSCode知道当前的类型是固定的，不会再进行改变，而interface由于有声明合并的存在，并不能确定最后的接口内到底有什么内容，所以仅仅只是显示了接口名而已。

如果我们下面添加一个同名接口，就会出现问题。

![image-20240119195952522](./assets/image-20240119195952522.png)

接下来看索引签名的一个问题：

```typescript
type MyRecord = { 
  [key: string]: string
  age: number // 报错 类型number的属性age不能赋值string索引类型string
}
```

因为索引签名已经规定了，键是string类型，值是string类型，下面我们要自定义自己的键值和上面规定的就不匹配了

所以，像这样的写法就错误了：

```typescript
type MyRecord = { 
  [key: string]: string
}

const record: MyRecord = {
  name: "jack",
  type: "admin",
  sex: "男",
  age: 20 // error
}
```

`record`前面属性键值都是匹配的，但是`age`不匹配，所以报错。

上面两个问题都搞清楚之后，下面的问题就好解决了：

```typescript
interface MyInterface { 
  name: string
}
type MyType = {
  name: string
}

const example1: MyType = { name: 'example2'}
const example2: MyInterface = { name: 'example1' }


interface MyRecord { 
  [key: string]: string
}

let record: MyRecord = {}
record = example1;
record = example2; // error
```

上面`MyInterface`和`MyType`明明一模一样，`example1`与`example2`的值也差不多。但是当`example2`赋值给`record`的时候，却报错了。

原因其实就是TS不能根据自己的类型推导，确定类型签名与接口的值是匹配的，因为接口存在声明合并的情况，而且索引签名也存在如果出现和索引键值不匹配的情况会报错。

当然这是一个很简单的情况，有时候在不经意之间出现了这个问题，确实有点找不到原因所在，比如有下面的函数:

```typescript
function useParams<ParamsOrKey extends string | Record<string, string | undefined>>() { }
useParams<MyType>()
```

`Record<string, string | undefined>`这个写法希望大家没有忘记，TS的工具函数，和下面这样写的意思是一样的：

```typescript
{
  [key:string]：string|undefined
}
```

不用管这个函数的泛型参数写的有点复杂，就是简单复刻了`react-router`路由的`useParams`钩子函数，其实就是接受一个字符串，或者索引类型的键值对。

当然泛型是上面的MyType类型别名的时候没有任何问题，但是如果是接口，直接报错：

```typescript
function useParams<ParamsOrKey extends string | Record<string, string | undefined>>() { }
// 错误： 类型“MyInterface”不满足约束“string | Record<string, string | undefined>”。
useParams<MyInterface>() 
```

如果你不知道上面的一些问题，这个错误够你找一天。

## 类的类型理解升级

在typescript中的类有两个点必须要理解

**1、在typescript中，类是结构化类型**

**2、在typescript中，类即声明值也声明类型，而且类的类型有两种：实例化对象类型与类构造函数类型**

### 类是结构化类型

与typescript中的其他类型一样，typescript根据结构比较类，与类的名称无关。

**类与其他类型是否兼容，要看结构**

如果一个常规对象定义了同样的属性和方法，那么也与类兼容

```typescript
class User {
  constructor(public id: number, public name: string) { }
  show(addr: string) { 
    console.log(addr)
  }
}
class Person {
  constructor(public id: number, public name: string) { }
  show(addr: string) { 
    console.log(this.id + "---" + this.name + "---" + addr)
  }
}

function desc(user: User) { 
  user.show("成都")
}

const u = new User(1, 'ruby');
const p = new Person(2, 'jack');

const a = {
  id: 1,
  name: 'ruby',
  show(addr: string): void {
    console.log("hello " + addr)
  },
}

desc(u);
desc(p);
desc(a);
```

> 不过稍微要注意的是，如果类中有private或者protected修饰的字段，情况就不一样了，typescript会触发检查

### 类即是值也是类型

```typescript
class MyMap { 
  state: Record<string, string> = {}

  get(key: string): string | undefined {
    return this.state[key]
  }
  set(key: string, value: string): void {
    this.state[key] = value
  }
  values(): string[] {
    return Object.values(this.state)
  }
  keys(): string[] {
    return Object.keys(this.state)
  }
  static of(...entries: [string, string][]): MyMap { 
    const map = new MyMap();
    entries.forEach(entry => map.set(entry[0], entry[1]))
    return map;
  }
}

const m1 = new MyMap();
m1.set("id","1")
m1.set("name", "jack")
console.log(m1.get("name"));
console.log(m1.values());

const m2 = MyMap.of(["name", "rose"], ["sex", "女"]);
console.log(m2.keys());
```

注意这句代码：

```typescript
const m1:MyMap = new MyMap();
```

按照上面的写法`m1:MyMap`中的`MyMap`很明显是类型，`new MyMap()`既然已经在操作了，那明显应该是个值。

但是，如果仅仅是这样的话，中间缺失了一环

上面的代码中，**m1指MyMap类的一个实例。这个是实例化类型**。我们可以通过`m1.xxx`调用对应的属性和方法

而`new MyMap()`这里既然表示是个值，那么他就应该有值所对应的类型，而且，对于静态方法和静态属性，我们不是还可以通过`MyMap.xxx`去调用吗？

所以，还有一个类型，表示的是`MyMap()`这个**构造函数的类型**

如果你觉得这么描述你不太清楚，我们换一种描述方式：

如果我现在有两个方法，其中一个方法需要的是对象，一个方法是类本身，那这个应该怎么限定？

```typescript
class User{
  constructor(public id: number, public name: string) { }
  show() {
    console.log(this.id, this.name);
  }
}

function method1(target:User) { 
  console.log(target.id);
  console.log(target.name);
  target.show();
}

function method2(target: new (...args: [number, string]) => User) {
  const t = new target(1, "jack");
}

method1(new User(1, "jack"));
method2(User);
```

**构造函数类型的表示:**

```typescript
new (...args:any[]) => any;
```

但是，我们怎么**表示MyMap类自身的构造函数类型**呢？**可以使用`typeof`关键字**

```typescript
type MyMapConstructorType = typeof MyMap;
```

甚至可以通过typescript给我们预留的工具，通过构造器类型再得到实例化类型：

```typescript
type MyMapInstanceType = InstanceType<MyMapConstructorType>;
```

当然，我们并看不见这个类型中具体有哪些，我们可以模仿着ES关于类的处理，来模拟一下，比如String，Map这些类，大家可以看一下`lib.es5.d.ts`中的源代码

**实例化类型的MyMap类型**

```typescript
interface MyMap {
  state: Record<string, string>
  get(key: string): string | undefined
  set(key: string, value: string): void
  values(): string[]
  keys(): string[]
}
```

**构造方法类型`typeof MyMap`**

```typescript
interface MyMapConstructor {
  new(): MyMap
  of(...entries: [string, string][]): MyMap
  readonly prototype:MyMap
}
```

所以，对于构造函数类型，我们反过来推导一样成立：

```typescript
var m: MyMapConstructor;
type M1 = typeof m;
type M2 = InstanceType<M1>;
```

如果你觉得MyMap复杂了一些，我们简化一下：

```typescript
class Person {
	constructor(public name: string) {}
}
type PersonInstance = InstanceType<typeof Person>
const person: PersonInstance = new Person('jack')

interface User {
	new (name: string): User
}
type UserInstance = InstanceType<User> // User
```

其实这就对应着我们在vue的代码中，为[模板标注类型](https://cn.vuejs.org/guide/typescript/composition-api.html#typing-component-template-refs)，可以看到有这样的写法：

```typescript
<script>
import {ref} from "vue"
import MyComp from "./components/MyComp.vue";

type MyCompConstructor = typeof MyComp;
type MyCompInstance = InstanceType<MyCompConstructor>;
const myComp = ref<MyCompInstance | null>(null)
// 简写
// const myComp = ref<InstanceType<typeof MyComp> | null>(null)

const openModal = () => {
  myComp.value?.open();
}
</script>

<template>
  <MyComp ref="myComp"/>
</template>  
```

`MyComp`实际得到的是vue的配置对象，其实就相当于`MyComp.vue.vue`文件中，我们所写在`script`中的内容，包括data，methods，生命周期函数等等。

通过`typeof MyComp`其实得到了vue组件的构造函数类型，然后再通过`InstanceType<MyCompConstructor>`得到真正的vue实例对象类型，有了这样的类型之后，我们才能在声明的变量中访问到`MyComp`暴露出来的方法

## 混入

### JavaScript中的混入

在JavaScript中实现对象的混入很简单，我们经常在使用，一般我们都通过浅拷贝，简单地将一个对象的属性和方法复制到另一个对象中来完成。最常见的做法是使用 `Object.assign()` 或展开运算符（`...`）来实现

#### 对象的混入

```typescript
const canEat = {
  eat: function () {
    console.log("eating");
  },
};

const canWalk = {
  walk: function () {
    console.log("walking");
  },
};

// const person = Object.assign({}, canEat, canWalk);
const person = { ...canEat, ...canWalk };

person.eat(); // eating
person.walk(); // walking
```

当然这是基于对象的，如果是基于类的，也可以，基本也是两种做法，最简单的，其实就是把上面的person转换为class，然后把对象上的属性加入到class的原型上去

#### 通过原型混入

```typescript
const canEat = {
  eat: function () {
    console.log("eating");
  },
};

const canWalk = {
  walk: function () {
    console.log("walking");
  },
};

// const person = Object.assign({}, canEat, canWalk);
// const person = { ...canEat, ...canWalk };

// person.eat(); // eating
// person.walk(); // walking

class Person {
  constructor(name) {
    this.name = name;
  }
}

// 将方法混入 Person 类的原型
Object.assign(Person.prototype, canEat, canWalk);

const person = new Person("Alice");
person.eat(); // eating
person.walk(); // walking
```

#### 通过闭包高阶函数混入

这种做法其实在以前React使用类组件的时候，高阶组件经常见到

```typescript
function withEating(Class) {
  return class extends Class {
    eat() {
      console.log("eating");
    }
  };
}

function withWalking(Class) {
  return class extends Class {
    walk() {
      console.log("walking");
    }
  };
}

class Person {
  constructor(name) {
    this.name = name;
  }
}

const EatingAndWalkingPerson = withWalking(withEating(Person));

const person = new EatingAndWalkingPerson("Bob");
person.eat(); // eating
person.walk() // walking
```

### Typescript实现混入

如果你理解了javascript混入，typescript的混入没有什么区别。我们通过typescript来实现一下高阶函数的混入。

这里有一个疑问需要解决一下，高阶函数的参数需要的是一个构造函数类型，如何声明一个构造函数类型呢？

要声明一个构造函数类型很简单，如下：

```typescript
type ClassConstructor = new (...args: any[]) => any;
```

其中，最关键的就是`new`这个关键字，表示该签名是一个构造函数，意味着使用这个类型的函数可以通过 `new` 关键字被实例化。

当然我们可以加入泛型：

```typescript
type Constructor<T = {}> = new (...args: any[]) => T;
```

那接下来的事情就简单了：

```typescript
// 类构造器的类型
type Constructor<T = any> = new (...args: any[]) => T;

// 第一个混入，增加了一个时间戳属性
function Timestamped<TBase extends Constructor>(Base: TBase) {
  return class extends Base {
    timestamp = Date.now();
  };
}

// 第二个混入，增加了一个打印方法
function Printable<TBase extends Constructor>(Base: TBase) {
  return class extends Base {
    print() {
      console.log(this);
    }
  };
}

// 基础类
class MyClass {
  constructor(public name: string) {}
}

// 创建一个混入了Timestamped和Printable的新类
const TimestampedPrintableMyClass = Timestamped(Printable(MyClass));

// 使用
const example = new TimestampedPrintableMyClass("test");
console.log(example.name); // 输出 'test'
console.log(example.timestamp); // 输出创建实例时的时间戳
example.print();
```

## 构造函数相关类型工具

[`ConstructorParameters<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#constructorparameterstype)从构造函数类型中获取构造函数参数的元组类型

```typescript
class User{
  constructor(public id:number, public name: string){}
}

type ConstructorParamsType1 = ConstructorParameters<typeof User>; // [id: number, name: string]
```

对于`ConstructorParameters`的实现其实和之前的[`ReturnType`](https://www.typescriptlang.org/docs/handbook/utility-types.html#returntypetype)十分类似，只不过现在我们需要构造函数类型去进行处理

```typescript
type MyConstructorParams<T extends abstract new (...args: any[]) => any> = T extends abstract new (...args: infer R) => any ? R : never;

type ConstructorParamsType2 = MyConstructorParams<typeof User>;
```

我们可以扩展一个场景实现一下效果：

```typescript
class Book {
  title: string;
  content?: string;
  constructor(title: string) {
    this.title = title;
  }
}
class CreateInstance<T extends new (...args: any[]) => any> {
  private ClassConstructor: T;
  constructor(classConstructor: T) {
    this.ClassConstructor = classConstructor;
  }

  getInstance(...args: ConstructorParameters<T>): InstanceType<T> {
    return new this.ClassConstructor(...args);
  }
}

const instanceCreator = new CreateInstance(Book);
const book = instanceCreator.getInstance("Typescript类型全解");
```

另外和构造函数类型直接相关的就是[`InstanceType<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#instancetypetype)类型工具了，这个我们之前就用过了，可以通过构造函数类型得到实例对象类型。

```typescript
class User{
  constructor(public id:number, public name: string){}
}

type U = InstanceType<typeof User>;
```

要去实现这个类型工具也非常简单：

```typescript
type MyInstanceType<T extends abstract new (...args: any[]) => any> = T extends abstract new (...args: any[]) => infer R ? R : never;

type InstanceUser = MyInstanceType<typeof User>;
```

再强调一句：**typeof User，这里的User代表的是值**

当然，可能会有些同学会思考，那么在TS中，可以直接写构造函数吗？

有这个思考，说明你对类型系统的认知还不够明确！

函数是具有二义性的，因此ES6中才有了箭头函数和类的区分，那我们TS中，如果你要使用类，别再考虑什么构造函数的写法，这是不正确的。要使用类，我们就应该使用class。要使用函数，那么这个函数就是一个普通函数。

不过这个思考非常有趣，我们可以接着这个错误思考，再来认知一下类的类型

```typescript
function Person(id: number, name: string, age: number) {
  this.id = id;
  this.name = name;
  this.age = age;
}
```

首先你这么写，在TS中就会直接报错，至少我们先把`this`的严格检查去掉`noImplicitThis`设置为`false`

但是这个我们在js中认知的构造函数，还不能直接`new`

```typescript
const person = new Person(1, 'John Doe', 30); // error
```

会告知你：**其目标缺少构造签名的 "new" 表达式隐式具有 "any" 类型**

因为不知道new的到底是什么，我们可以使用简单的断言

```typescript
const person = new (Person as any)(1, 'John Doe', 30);
```

来屏蔽这个错误，也能去掉严格检查的`noImplicitAny`设置为`false`

但是就算如此，我们得到的person，也仅仅是一个`any`类型的值，所以是没有任何TS提示的。

而且最关键的，如果我们使用InstanceType，试图通过这个工具帮我们找到实例对象类型也是徒劳的。

```typescript
type PersonInstance = InstanceType<typeof Person>; // error
```

会告知你：**类型“(id: number, name: string, age: number) => void”提供的内容与签名“new (...args: any): any”不匹配**

**因为typeof Person获取的仅仅就只是一个函数类型，而不会是一个构造函数类型**

我们只能人为的构造类型去填补这些缺陷：

```typescript
function Person(id: number, name: string, age: number) {
  this.id = id;
  this.name = name;
  this.age = age;
}

interface Person {
  id: number;
  name: string;
  age: number;
}
type PersonConstructor = new (id: number, name: string, age: number) => Person;
//当然也能写成接口形式：
// interface PersonConstructor {
//   new(id: number, name: string, age: number): Person;
//   readonly prototype:Person
// }

type PersonInstance = InstanceType<PersonConstructor>;

const person:PersonInstance = new (Person as any)(1, 'John Doe', 30);
```

除了[`ConstructorParameters<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#constructorparameterstype)和[`InstanceType<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#instancetypetype) 这两个类型工具之外，再给大家介绍一个常用的类型工具[`Awaited<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)

[`Awaited<Type>`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)可以用来获取`Promise`中的类型(如await、then方法返回的被Promise包裹的数据的类型)。

其中Promise是我们常用的异步类，本身就有`Promise`类型和`PromiseConstructor`类型

```typescript
type T = Awaited<Promise<Person>>; // Person
```

`Awaited`在我们处理异步场景的时候非常有用。

比如有时候我们从第三方库就仅仅能获取接口，并且这个接口可能还返回的是一个Promise类型，那么我们就可以通过`Awaited`帮我们获取具体函数返回的`Promise`类型的泛型，也就是真正的数据类型：

```typescript
interface User {
  id: number;
  firstName: string;
  lastName: string;
  age: number;
}
async function fetchUser(): Promise<User> {
  const data = await fetch(
    "https://mock.mengxuegu.com/mock/65b1f3d1c4cd67421b34cd0c/mock_ts/user"
  ).then((res) => {
    return res.json();
  });
  return data;
}
```

比如上面的`fetchUser()`是一个第三方库的函数，如果我们希望获取真正返回的数据`User`的类型，就可以使用`Awaited`

```typescript
type UserFetch = Awaited<ReturnType<typeof fetchUser>>

const user: UserFetch = {
  id: 1,
  firstName: "yuan",
  lastName: "jin",
  age: 18,
}
```

```typescript
type Awaited<T> = T extends null | undefined ? T : // 当T是null | undefined时就直接取值
    T extends object & { then(onfulfilled: infer F, ...args: infer _): any; } ? // `await` 仅使用可调用的 `then` 来解包对象类型。 非对象类型不会被解包
        F extends ((value: infer V, ...args: infer _) => any) ? // 如果“then”的参数是可调用的，则提取第一个参数
            Awaited<V> : // 递归调用Awaited，将解开的类型V传入
        never : // `then` 的参数不可调用获取never
    T; // 不是对象类型或者没有then的时候直接获取T类型
```

也就是说，Awaited可以深层嵌套，如果没有Promise的话，就直接返回类型：

```typescript
type A = Awaited<Promise<string>>; // string
  
type B = Awaited<Promise<Promise<number>>>; // number
    
type C = Awaited<boolean | Promise<number>>; // number | boolean

type D = Awaited<number>; // number 

type E = Awaited<null>; // null
```

那如果，我希望传入的如果不是`Promise`类型就直接报错呢？我们完全可以将`Awaited`再封装一下，使用`PromiseLike`

```typescript
type MyAwaited<T extends PromiseLike<any>> = Awaited<T>;

//......

type F = MyAwaited<number>; // error 类型“number”不满足约束“PromiseLike<any>”。 

type G = MyAwaited<null>; // error 类型“null”不满足约束“PromiseLike<any>”。
```

# 装饰器

## 理解装饰器

**装饰器（Decorator）其实是面向对象中的概念，在一些纯粹的面向对象的类型语言中早就有装饰器的内容了，在**java中叫**注解**，在**C#中叫**特征。装饰器并不是Typescript新引出的概念，是JavaScript本身就支持的内容。而且，出来的还特别早，在ES6的时候，就已经提出了装饰器。只不过，将近10年过去了，装饰器的规范几乎从头开始重写了好几次，但它还没有成为规范的一部分。到现在，2024年，也才刚刚进展到第3阶段不久

前些年随着面向对象语言的流行，JavaScript的装饰器也一直备受期待，不过由于 JavaScript 不是仅仅局限于基于浏览器的应用程序，规范的制定者必须考虑到可以执行 JavaScript 的各种平台上javascript上执行的情况，规范也迟迟未定下来。

不过世事变迁，现在纯前端的框架也来到了react18，vue3的时代，这两个框架都倾向于使用更加模块化和函数式的编程风格。这种风格更有利于实现摇树优化（Tree Shaking），这是现代前端构建工具（如 Webpack、Rollup）中的一个关键特性

不过Angular 就一直在广泛使用装饰器，还有nodejs流行的后端框架NestJS对装饰器也有很好的支持

无论怎么样，装饰器理论是很优秀的，对于我们对整个程序设计的理解是有帮助的。

### 装饰器模式

其实在程序设计中，一直有[装饰器模式](https://refactoringguru.cn/design-patterns/decorator)，它一种结构设计模式，通过将对象置于包含行为的特殊包装器对象中，可以将新的行为附加到对象上

```javascript
// 组件接口
class TextMessage {
  constructor(message) {
    this.message = message;
  }

  getText() {
    return this.message;
  }
}

// 装饰器基类
class MessageDecorator {
  constructor(textMessage) {
    this.textMessage = textMessage;
  }

  getText() {
    return this.textMessage.getText();
  }
}

// 具体装饰器
class HTMLDecorator extends MessageDecorator {
  getText() {
    const msg = super.getText();
    return `<p>${msg}</p>`;
  }
}

class EncryptDecorator extends MessageDecorator {
  getText() {
    const msg = super.getText();
    // 加密逻辑
    return this.encrypt(msg);
  }
  encrypt(msg) {
    return msg.split("").reverse().join("");
  }
}

// 使用
let message = new TextMessage("Hello World");
message = new HTMLDecorator(message);
message = new EncryptDecorator(message);

console.log(message.getText()); // 输出加密的 HTML 格式文本

```

这是面向对象的写法，其实在js中，我们也能写成函数式的，因为上面的写法，我们完全可以使用高阶函数替代

```javascript
// 基础消息类
class TextMessage {
  constructor(message) {
    this.message = message;
  }

  getText() {
    return this.message;
  }
}

// 高阶函数 - HTML装饰器
function HtmlDecoratedClass(BaseClass) {
  return class extends BaseClass {
    getText() {
      const originalText = super.getText();
      return `<p>${originalText}</p>`;
    }
  };
}

// 高阶函数 - 加密装饰器
function EncryptDecoratedClass(BaseClass) {
  return class extends BaseClass {
    getText() {
      const originalText = super.getText();
      // 这里应该是你的加密逻辑
      return this.encrypt(originalText);
    }
    encrypt(msg) {
      // 简单处理加密
      return msg.split("").reverse().join("");
    }
  };
}

// 使用装饰器
let DecoratedClass = HtmlDecoratedClass(TextMessage);
DecoratedClass = EncryptDecoratedClass(DecoratedClass);

const messageInstance = new DecoratedClass("Hello World");
console.log(messageInstance.getText()); // 输出被 HTML 格式化并加密的文本
```

### 装饰器的作用

这样很简单的实现了装饰器的设计模式，但是这样的代码实际上在工作中还是有一些问题，比如我们创建一个用户，然后可能在后期，我们需要对用户中的数据进行验证：

```typescript
class User { 
  // 注意：严格检查(strict)不赋初始值会报错
  // 演示可以设置 strictPropertyInitialization: false
  loginId: string; // 必须是3-5个字符
  loginPwd: string; // 必须是6-12个字符
  age: number; // 必须是0-100之间的数字
  gender: "男" | "女";
}

const u = new User();

// 对用户对象的数据进行验证
function validateUser(user: User) { 
  // 对账号进行验证
  // 对密码进行验证
  // 对年龄进行验证
  // ...
}
```

这实际上，是要求对类的属性都需要进行处理，是不是就要进行装饰。我们下面的`validateUser`这个函数，实际就在处理这个问题。这咋一看没有什么问题，但是，其实应该在我们写类，写属性的时候，对这个属性应该怎么处理才是最了解的。而不是当需要验证的时候，再写函数进行处理。

当然，你可能会说，把`validateUser`这个函数写到类中去不就行了？

```typescript
class User { 
  // 注意：严格检查(strict)不赋初始值会报错
  // 演示可以设置 strictPropertyInitialization: false
  loginId: string; // 必须是3-5个字符
  loginPwd: string; // 必须是6-12个字符
  age: number; // 必须是0-100之间的数字
  gender: "男" | "女";

  validate() { 
    // 对账号进行验证
    // 对密码进行验证
    // 对年龄进行验证
    // ...
  }
}
```

可以，但是并没有解决我们提出的问题：当我们写这个类的属性的时候，对这个属性应该是最了解的。如果我们能在写属性的时候，就直接可以定义这些验证是最舒服的。

还有一个问题，现在仅仅是User这个类，那么我们还有其他的类需要验证，也是差不多的验证长度啊，是不是必须得啊，对这个属性的描述是什么啊，这些都需要。那我们肯定在另外一个类中，还需要来上`validate`函数这一套。能不能有一种语法机制，帮我们处理这个问题呢？

装饰器就可以帮我们解决这些问题

**1、关注点分离**：写属性，然后再写函数处理，其实就分离了我们的关注点

**2、代码重复**：不同的类可能只是属性不一样，但是可能需要验证，分析或者处理的内容实际上差不多

**伪代码**

```typescript
class User { 
  @required
  @range(3, 5) 
  @description("账号")  
  loginId: string; // 中文描述：账号，验证：1.必填 2.必须是3-5个字符
  ......
}
```

这两个**问题产生的根源其实就是我们在定义某些信息的时候，能够附加的信息有限，如果能给这些信息装饰一下，添加上有用的信息，就能处理了，这就是装饰器**

所以**装饰器的作用：为某些属性、类、方法、参数提供元数据信息(metadata)**

又来一个名词：

**元数据：描述数据的数据**，上面的伪代码中，这三个装饰器`@required` `@range(3, 5)` `@description("账号")` 其实就是用来描述loginId这么一个数据的。其实meta这个词，我们早就见过，在`html`中，`meta`标签就是用来描述这个html文档信息的

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <!-- 文档编码 -->
  <meta charset="UTF-8">
  <!-- 视口尺寸 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
</body>
</html>
```

还有著名的公司`Facebook`，改了名字，叫`Meta`，你就知道这个公司名真正的含义了

## 装饰器的本质

无论如何，在JS中，装饰器的本质是什么？虽然作用是提供元数据，但是并不是一个简单数据就能搞定的，因此**装饰器本身就是就是一个函数**，并且装饰器是属于JS的，并不是简简单单的TS的类型检查，是要参与运行的。

装饰器可以修饰：

*   类
*   成员（属性 + 方法）
*   参数

## tsconfig设置

由于现在装饰器没有正式形成规范，因此，在TS中使用装饰器，需要打开装饰器设置：

```typescript
"experimentalDecorators": true
```

## 类装饰器

类装饰器本质是一个函数，该函数接收一个参数，表示类本身（构造函数本身）

使用装饰器 `@` 得到一个函数

在TS中，构造函数的表示

*   `Function`
*   **`new (...args:any[]) => any`**

```typescript
// 定义为Function
function classDecoration(target: Function) { 
  console.log("classDecoration");
  console.log(target)
}
@classDecoration
class A { }
```

```typescript
// 定义为构造函数
function classDecoration(target: new (...args: any[]) => any) {
  console.log("classDecoration");
  console.log(target)
}
@classDecoration
class A { }
```

并且**构造器是在定义这个类的时候，就会运行**。而不是必须要等到你 `new` 对象的时候才会执行。

从执行之后的打印结果可以看出，target就是这个类本身：

```text
classDecoration
[class A]
```

上面的代码，我们编译之后，是下面的样子：

```javascript
"use strict";
var __decorate = (this && this.__decorate) || function (decorators, target, key, desc) {
    var c = arguments.length, r = c < 3 ? target : desc === null ? desc = Object.getOwnPropertyDescriptor(target, key) : desc, d;
    if (typeof Reflect === "object" && typeof Reflect.decorate === "function") r = Reflect.decorate(decorators, target, key, desc);
    else for (var i = decorators.length - 1; i >= 0; i--) if (d = decorators[i]) r = (c < 3 ? d(r) : c > 3 ? d(target, key, r) : d(target, key)) || r;
    return c > 3 && r && Object.defineProperty(target, key, r), r;
};
function classDecoration(target) {
    console.log("classDecoration");
}
let A = class A {
};
A = __decorate([
    classDecoration
], A);
```

其实通过编译之后的代码，就可以看到，直接运行了`__decorate`函数

### 泛型约束

我们之前讲过泛型构造函数，所以构造函数可以写成泛型的

```typescript
// 泛型类型别名
type constructor<T = any> = new (...args: any[]) => T;
function classDecoration(target: constructor) {
  console.log("classDecoration");
  console.log(target)
}
@classDecoration
class A { }
```

这样，我们可以通过泛型约束，对要使用装饰器的类进行约束了

```typescript
type constructor<T = any> = new (...args: any[]) => T;
type User = {
  id: number
  name: string
  info(): void
}

function classDecoration<T extends constructor<User>>(target: T) {
  console.log("classDecoration");
  console.log(target)
}
@classDecoration
class A { 
  constructor(public id: number, public name: string) { }
  info(){}
}
```

我们说装饰器其实是个函数，我们也能通过像函数那样调用，甚至传参，但是现在第一个参数target给固定限制了，该怎么处理呢？

### 装饰器工厂模式

我们可以**工厂模式**就能轻松解决这个问题，普通函数，返回一个装饰器函数就行了

```typescript
type constructor<T = any> = new (...args: any[]) => T;
function classDecorator<T extends constructor>(str: string) {
  console.log("普通方法的参数:" + str);
  return function (target: T) { 
    console.log("类装饰器" + str)  
  }
}

@classDecorator("hello")
class A { 
}
```

通过工厂模式既然能够返回一个函数，那么也能返回一个类，我们其实也能通过这种方式对原来的类进行修饰。

```typescript
type constructor<T = any> = new (...args: any[]) => T;

function classDecorator<T extends constructor>(target: T) {
  return class extends target {
    public newProperty = "new property";
    public hello = "override";
    info() {
      console.log("this is info");
    }
  };
}
@classDecorator
class A{ 
  public hello = "hello world";
}
const objA = new A();

console.log(objA.hello);
console.log((objA as any).newProperty); // 很明显，没有类型
(objA as any).info();
export {}
```

虽然可以这么做，但是很明显，返回的新的类，并不知道有新加的内容。

### 多装饰器

类装饰器不仅仅能写一个，还能写多个

```typescript
type constructor<T = any> = new (...args: any[]) => T;
function classDecorator1<T extends constructor>(str: string) {
  console.log("classDecorator1的参数:" + str);
  return function (target: T) { 
    console.log("classDecorator1类装饰器" + str)  
  }
}
function classDecorator2<T extends constructor>(str: string) {
  console.log("classDecorator2的参数:" + str);
  return function (target: T) { 
    console.log("classDecorator2类装饰器" + str)  
  }
}


@classDecorator1("1")
@classDecorator2("2")
class A { 
}
```

不过，注意执行之后的打印顺序：

```text
classDecorator1的参数:1
classDecorator2的参数:2
classDecorator2类装饰器2
classDecorator1类装饰器1
```

装饰器的执行很明显是**从下到上**的

## 属性装饰器

属性装饰器也是一个函数，该函数至少需要两个参数

\*\*参数一：\*\*如果是静态属性，为类本身；如果是实例属性，为类的原型

\*\*参数二：\*\*字符串，表示属性名

```typescript
function d(target: any, key: string) { 
  console.log(target, key);
  console.log(target === A.prototype);
}

class A { 
  @d
  prop1: string;
  @d
  prop2: string;
}
```

当然，属性装饰器也能写成工厂模式：

```typescript
function d() {
  return function d(target: any, key: string) {
    console.log(target, key)
  }
}

class A {
  @d()
  prop1: string;
  @d()
  prop2: string;
}
```

也可以传值进去

```typescript
function d(value: string) { 
  return function d(target: any, key: string) { 
    target[key] = value;
  }
}

class A { 
  @d("hello")
  prop1: string;
  @d("world")
  prop2: string;
}

console.log(A.prototype);
```

**注意**，target是类的原型，因此这里赋值其实是赋值在类原型上的，而不是实例上。

**当属性为静态属性时，target得到的结果是A的构造函数**

```typescript
function d() {
  return function d(target: any, key: string) {
    console.log(target, key)
  }
}

class A {
  @d()
  prop1: string;
  @d()
  static prop2: string;
}
```

> \*\*补充：\*\*当你尝试通过装饰器给属性赋值时，它实际上是在原型上设置了这些值，这意味着所有实例将共享这些属性值，而不是每个实例拥有自己的独立值。
>
> 如果你要解决这个问题，你需要确保装饰器在每个类实例创建时为实例属性赋值。这通常是通过在构造函数中设置这些属性来完成的，但是由于装饰器不能直接访问类的构造函数，我们可以使用一点策略来解决。
>
> 下面的做法需要设置：`"noImplicitAny": false,`
>
> ```typescript
> function d(value: string) {
>  return function (target: any, key: string) {
>    if (!target.__initProperties) {
>      target.__initProperties = function () {
>        for (let prop in target.__props) {
>          this[prop] = target.__props[prop];
>        }
>      };
>      target.__props = {};
>    }
>    target.__props[key] = value;
>  };
> }
>
> class A {
>  @d("hello")
>  prop1: string;
>
>  @d("world")
>  prop2: string;
>
>  constructor() {
>    if (typeof this["__initProperties"] === "function") {
>      this["__initProperties"]();
>    }
>  }
> }
>
> const a = new A();
> console.log(a.prop1); // Output: "hello"
> console.log(a.prop2); // Output: "world"
> ```

## 方法装饰器

方法装饰器也是一个函数，该函数至少需要三个参数

*参数一：如果是静态方法，为类本身*(类构造函数类型)；如果是实例方法，为类的原型(对象类型)

\*\*参数二：\*\*字符串，表示方法名

\*\*参数三：\*\*属性描述对象，*其实就是js的Object.defineProperty()中的属性描述对象{value\:xxx,writable\:xxx, enumerable\:xxx, configurable\:xxx}*

上节课属性不是也讲过参数一也是这种情况吗？如果非要区分开静态方法和实例方法，其实分开设置也行：

```typescript
function d0() {
  return function d(target: Record<string,any>, key: string) {
    console.log(target, key)
  }
}
function d1() {
  return function d(target: Record<string,any>, key: string, descriptor: PropertyDescriptor) {
    console.log(target, key, descriptor)
  }
}
function d2() {
  return function d(target: new (...args:any[])=>any, key: string, descriptor: PropertyDescriptor) {
    console.log(target, key, descriptor)
  }
}

class A {
  @d0()
  prop1: string;
  prop2: string;
  @d1()
  method1() { }
  @d2()
  static method2() { }
}
```

为了减少讲解的麻烦，这里还是直接用any

```typescript
function d() {
  return function d(target: any, key: string, descriptor: PropertyDescriptor) {
    console.log(target, key, descriptor)
  }
}

class A {
  prop1: string;
  prop2: string;
  @d()
  method1(){}
}

const objA = new A();

for(let prop in objA){
  console.log(prop)
}
```

结果：

```shell
{} method1 {
  value: [Function: method1],
  writable: true,
  enumerable: false,
  configurable: true
}
prop1
prop2
```

通过结果可以看到，方法默认并没有遍历，因为`enumerable: false`，那我们完全可以通过属性描述符进行修改

```typescript
function enumerable() {
  return function d(target: any, key: string, descriptor: PropertyDescriptor) {
    console.log(target, key, descriptor)
    descriptor.enumerable = true;
  }
}

class A {
  prop1: string;
  prop2: string;
  @enumerable()
  method1(){}
}

const objA = new A();

for(let prop in objA){
  console.log(prop)
}
```

既然可以这么做，那么我们的操作性就大大增加了，比如我们完全可以修改属性描述符的value值，让其变为执行其他的内容

```typescript
function enumerable() {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    console.log(target, key, descriptor)
    descriptor.enumerable = true;
  }
}

// 被废弃的方法
function noUse() { 
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    descriptor.value = function () { 
      console.log("被废弃的方法");
    }
  }
}

class A {
  prop1: string;
  prop2: string;
  @enumerable()
  method1() { }
  
  @enumerable()
  @noUse()  
  method2() {
    console.log("正常执行......")
  }
}

const objA = new A();

for(let prop in objA){
  console.log(prop)
}
// 执行被废弃的方法
objA.method2();
```

甚至于，我们还能实现方法的拦截器

```typescript
function enumerable() {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    console.log(target, key, descriptor)
    descriptor.enumerable = true;
  }
}

// 被废弃的方法
function noUse() { 
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    descriptor.value = function () { 
      console.log("被废弃的方法");
    }
  }
}

function interceptor(str: string) { 
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    const temp = descriptor.value;
    descriptor.value = function (...args: any[]) { 
      console.log("前置拦截---" + str);
      temp.call(this, args);
      console.log("后置拦截---" + str);
    }
  }
}

class A {
  prop1: string;
  prop2: string;
  @enumerable()
  method1() { }
  
  @enumerable()
  @noUse()  
  method2() {
    console.log("正常执行......")
  }

  @enumerable()
  @interceptor("interceptor")
  method3(str: string) {
    console.log("正在执行 method3:" + str)
  }
}

const objA = new A();

for(let prop in objA){
  console.log(prop)
}
// 执行被废弃的方法
objA.method2();

// 拦截
objA.method3("hello world");
```

## 访问器属性装饰器

\*\*参数一：\*\*类的原型(对象类型)

\*\*参数二：\*\*字符串，表示方法名

**参数三：** 属性描述对象，其实就是js的Object.defineProperty()中的属性描述对象{set\:Function,get\:Function, enumerable\:xxx, configurable\:xxx}

```typescript
function d(str: string) {
  return function d<T>(target: any, key: string, descriptor: TypedPropertyDescriptor<T>) {
    console.log(target, key)
    const temp = descriptor.set!;
    descriptor.set = function (value: T) {
      console.log("前置", str)
      temp.call(this, value);
      console.log("后置", str)
    }
  }
}

class User{
  public id: number;
  public name: string;
  private _age: number;

  @d("hello")
  set age(v: number) {
    console.log("set", v);
    this._age = v;
  }
}

const u = new User();
u.age = 10;
```

## 方法参数装饰器

方法参数几乎和属性装饰器一致，只是多了一个属性

\*\*参数一：\*\*如果是静态属性，为类本身；如果是实例属性，为类的原型

\*\*参数二：\*\*字符串，表示方法名

\*\*参数三：\*\*表示参数顺序

```typescript
function paramDecorator(target: any, key: string, index: number) { 
  console.log(target, key, index)
}

class A {
  method1(@paramDecorator id: number, @paramDecorator name: string) { 
    console.log("---", id, name)
  }
}

const objA = new A();
objA.method1(1, "hello");
```

当然，也能写成工厂模式

```typescript
function paramDecorator() { 
  return function(target: any, key: string, index: number) { 
    console.log(target, key, index)
  }
}

class A {
  method1(@paramDecorator() id: number, @paramDecorator() name: string) { 
    console.log("---", id, name)
  }
}

const objA = new A();
objA.method1(1, "hello");
```

我们稍微处理一下，在原型上加上属性看看效果：

```typescript
function paramDecorator(paramName: string) { 
  return function(target: any, key: string, index: number) { 
    !target.__params && (target.__params = {});
    target.__params[index] = paramName;
  }
}

class A {
  method1(@paramDecorator("id") id: number, @paramDecorator("name") name: string) { 
    console.log("---", id, name)
  }
}

const objA = new A();
console.log(A.prototype); // { __params: { '0': 'id', '1': 'name' } }
```

## [reflect-metadata](https://www.npmjs.com/package/reflect-metadata)

`reflect-metadata` 是一个 JavaScript 库，用于在运行时访问和操作装饰器的元数据。它提供了一组 API，可以读取和写入装饰器相关的元数据信息。

我上面通过自己封装函数来处理类和类成员相关的元数据，但是相关能力比较薄弱，借助 Reflect-metadata 来解决提供元数据的处理能力。

### 安装

```javascript
npm install reflect-metadata
```

**`tsconfig.json`设置**

```typescript
"experimentalDecorators": true,
"emitDecoratorMetadata": true
```

**引入**

```typescript
import "reflect-metadata";
```

### 基本语法

#### 定义元数据

**声明性定义：**

```typescript
@Reflect.metadata(metadataKey, metadataValue)
```

```typescript
@Reflect.metadata("classType", "A类-1")
class A { 
  prop1: string;
  method() { }
}
```

**命令式定义：**

```typescript
Reflect.defineMetadata(metadataKey, metadataValue, 定义元数据的对象, propertyKey?);
```

```typescript
class A { 
  prop1: string;
  method() { }
}

Reflect.defineMetadata("classType", "A类-2", A);
```

#### 获取元数据

```typescript
Reflect.getMetadata(metadataKey, 定义元数据类):返回metadataValue
```

```typescript
console.log(Reflect.getMetadata("classType", A));
```

### 工厂模式

也可以将上面的处理封装为工厂模式，使用起来更加方便

**方式1：**

```typescript
const ClassTypeMetaKey = Symbol("classType");

function ClassType(type: string) {
  return Reflect.metadata(ClassTypeMetaKey, type);
}

@ClassType("A类-1")
class A { 
  prop1: string;
  method() { }
}

console.log(Reflect.getMetadata(ClassTypeMetaKey, A));
```

**方式2：**

```typescript
type constructor<T = any> = new (...args: any[]) => T;

const ClassTypeMetaKey = Symbol("classType");

function ClassType(type: string) {
  return <T extends constructor>(target:T) => {
    Reflect.defineMetadata(ClassTypeMetaKey, type, target);
  }
}

@ClassType("A类-2")
class A { 
  prop1: string;
  method() { }
}

console.log(Reflect.getMetadata(ClassTypeMetaKey, A));
```

### 成员属性和方法的处理

基本语法API都基本差不多，不过属性和方法是有两种状态的，**实例的和静态的，对应的对象分别是对象原型和类本身**

```typescript
class A{
  // @Reflect.metadata("propType1", "prop1-value")
  prop1: string;
  // @Reflect.metadata("propType2", "prop2-value")
  static prop2: string;

  @Reflect.metadata("methodType1","method1-value")
  method1() { }

  @Reflect.metadata("methodType2","method2-value")
  static method2() {}
}

Reflect.defineMetadata("propType1", "prop1-value", A.prototype, "prop1");
Reflect.defineMetadata("propType2", "prop2-value", A, "prop2");

console.log(Reflect.getMetadata("propType1", A.prototype, "prop1"));
console.log(Reflect.getMetadata("propType2", A, "prop2"));

console.log(Reflect.getMetadata("methodType1", A.prototype, "method1"));
console.log(Reflect.getMetadata("methodType2", A, "method2"));
```

我们可以稍微封装一下，简单的得到一些我们想要的效果:

```typescript
const formatMetadataKey = Symbol("format");
function format(formatString: string) {
  return Reflect.metadata(formatMetadataKey, formatString);
}
function getFormat(target: any, propertyKey: string) {
  return Reflect.getMetadata(formatMetadataKey, target, propertyKey);
}

class Greeter {
  @format("Hello, %s")
  greeting: string;
  constructor(message: string) {
    this.greeting = message;
  }
  greet() {
    let formatString = getFormat(this, "greeting");
    return formatString.replace("%s", this.greeting);
  }
}

const objG = new Greeter("world");
// console.log(objG.greet()); // "Hello, world"

const objG = new Greeter("world");
// console.log(objG.greet());

// greet封装在外面也是一样的道理
function greet(obj: any, key: string) {
  let formatString = getFormat(obj, key);
  return formatString.replace("%s", obj[key]);
}

const g = greet(objG, "greeting");
console.log(g);
```

## [class-transformer](https://www.npmjs.com/package/class-transformer)

给大家介绍两个基于[reflect-metadata](https://www.npmjs.com/package/reflect-metadata)元数据实现的比较有用的功能库

[class-transformer](https://www.npmjs.com/package/class-transformer)可以很方便的将普通对象转换为类的某些实例，这个功能在某一些时候非常好用。

比如我们在很多时候，从后端获取的数据，都是一些简单的json格式的数据，有些数据可能需要经过前端的再处理，如下：

```json
{
  "id": 1,
  "firstName": "Nancy",
  "lastName": "Lopez",
  "age": 35
}
```

为了简单方便，可以使用远程的mock模拟数据，比如[easy mock](https://mock.mengxuegu.com/login)，直接简单登录之后即可使用，使用过程就两步：

1、创建项目

2、创建接口

再复杂一点的时候可以自己去阅读网站的文档

我们可以创建如下的简单数据

```json
{
  code: 200,
  "data|10": [{
    "id|+1": 1,
    "firstName": "@first",
    "lastName": "@last",
    "age|9-45": 1
  }],
  msg: "成功"
}
```

从后端获取的是上面的数据，可能前端还需要一些功能，比如获取全名，比如判断是否成年，我们可以创建一个类进行封装处理

```typescript
class User { 
  id: number
  firstName: string
  lastName: string
  age: number
  
  getFullName() { 
    return this.firstName + " "+ this.lastName;
  }

  isAdult() { 
    return this.age > 18 ? "成年人" : "未成年人";
  }
}

// 模拟数据返回格式
interface Result<T> {
  code: number;
  data: T;
  msg: string
}
```

这在我们获取数据的时候，**如果直接获取的就是简单json数据，倒是没什么影响，但是不能访问自己封装的函数**

```typescript
fetch("https://mock.mengxuegu.com/mock/65b1f3d1c4cd67421b34cd0c/mock_ts/list")
  .then(res => res.json())
  .then( (res:Result<User[]>) => { 
    console.log(res.code);
    console.log(res.msg);

    const users = res.data;

    for (const u of users) {
      console.log(u.id + " " + u.firstName);
      // console.log(u.id + " " + u.getFullName() + " " + u.isAdult()); //error
    }
  })
```

这里，就可以使用`class-transformer`它可以自动的将数据和我们封装的类进行映射，使用也非常的简单

```typescript
import "reflect-metadata"
import { plainToInstance } from 'class-transformer';

fetch("https://mock.mengxuegu.com/mock/65b1f3d1c4cd67421b34cd0c/mock_ts/list")
  .then(res => res.json())
  .then( (res:Result<User[]>) => { 
    console.log(res.code);
    console.log(res.msg);

    const users = res.data;
    const us = plainToInstance(User, users);

    for (const u of us) {
      // console.log(u.id + " " + u.firstName);
      console.log(u.id + " " + u.getFullName() + " " + u.isAdult());
    }
  })
```

这样就正常的获取了User类所修饰的内容

## [class-validator](https://www.npmjs.com/package/class-validator)

这个库同样是基于[reflect-metadata](https://www.npmjs.com/package/reflect-metadata)元数据实现的比较有用的功能库，通过名字大家就知道，这个库可以用来对类进行验证

这个库使用也非常的简单，基本也就知晓两步就ok

1、相关装饰器的绑定

2、验证方法的调用

```typescript
import "reflect-metadata";
import { validate, IsNotEmpty, Length, Min, Max, IsPhoneNumber } from "class-validator";

class User {
  @IsNotEmpty({ message: "账号不能为空" })
  @Length(3, 5, { message: "账号必须是3-5个字符" })
  loginId: string; 

  @Min(9)
  @Max(45)  
  age: number;

  @IsPhoneNumber("CN")
  tel: string;
}

const u = new User();

validate(u).then(errors => { 
  console.log(errors)
})
```

# 工程化

## 模块的编译结果

**src/index.ts**

```typescript
import { show } from "./myModule";
show(); 
```

**src/myModule.ts**

```typescript
export function show() { 
  console.log("show")
}
```

当没有配置tsconfig的时候，直接使用命令 `tsc src/index.ts` 也能帮助我们编译模块化的代码，最后的结果大致为：

```typescript
// index.js
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
var myModule_1 = require("./myModule");
(0, myModule_1.show)(); 

// myModule.js
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
exports.show = void 0;
function show() {
	console.log("show:");
}
exports.show = show;
```

代码很明显是处理了为了`commonjs`模块化，因为默认`target`是`es3`，当`target`是`es3/es5`的时候，默认使用的模块化就是`commonjs`，也就是配置属性就是`module:commonjs`。

使用`tsc --init`生成`tsconfig.json`配置文件之后，默认生成的`target`是`es2016`，`module`是`commonjs`。

当然这些大家都能知道，就会以为，在typescript中，模块化是个小case，实际上，他是一个大boss，如果我们基础知识稍微有那么一点不牢固，就会给我们带来很多困扰。因为模块化还涉及到一个很基础，但是非常复杂的基础知识点，模块解析策略，再加上typescript给我们的一些干扰，会导致有时候出现了问题不知道如何排查。

来吧，我们看看会出现哪些问题：

## module

首先在typescript5.x的版本中，module能取如下的值：

```shell
none
commonjs
amd
umd
system
es6/es2015
es2020
es2022
esnext
node16
nodenext
```

## 默认值

当`target`取值为`ES3`或者`ES5`的时候，`module`的值默认为`commonjs`

当`target`取值为其他的时候，`module`的值默认为`ES6/ES2015 module`

在有打包器环境中，也就是有webpack，vite等大家常用的项目中，可能你知道commonjs和ESM的区别，但你并不会怎么留意这两个的一些细节。

## ES6 模块化所引发的问题

首先通过`tsc --init` 生成默认的`tsconfig.json`文件

```typescript
{
  "compilerOptions": {
    "target": "es2016",                                  
    "module": "commonjs",                                
    "outDir": "./dist",  // 编译后.js文件的位置                                 
    "esModuleInterop": true,                             
    "forceConsistentCasingInFileNames": true,            
    "strict": true,                                      
    "skipLibCheck": true                                 
  }
}
```

直接运行`tsc`,在dist目录下生成了编译之后的`index.js`文件和`myModule.js`文件。运行命令 `node dist/index.js`，是可以执行的。

如果注释`"module": "commonjs"`之后，生成的.js文件，很明显不再是commonjs模块化的了，而是支持ESM的。因为这时候`module`取值是默认的`ES6`，但是，这个时候我们是不能直接通过node运行的。

```shell
(node:15598) Warning: To load an ES module, set "type": "module" in the package.json or use the .mjs extension.
(Use `node --trace-warnings ...` to show where the warning was created)
/Users/yingside/Desktop/ts/test4/dist/index.js:1
import { show } from "./myModule";
^^^^^^
......
```

虽然在 Node.js 中(>=12.20 版本)可以使用原生 ES Module，但必须遵循下面的规则。

*   文件以 `.mjs` 结尾；
*   package.json 中声明`type: "module"`。

我们可以根据上面的两个规则，自行更改，这里当然最好是直接更改`package.json`，修改`.mjs`结尾的话，还需要将`.ts`文件修改为`.mts`，编译的时候才会自动编译为`.mjs`，这还会引发其他的一些问题，我们暂时不考虑。

但是就算是`package.json` 中加上了`type: "module"`了之后，运行还是报错：

```shell
node:internal/errors:496
    ErrorCaptureStackTrace(err);
    ^

Error [ERR_MODULE_NOT_FOUND]:......
```

当然了，你可以说我干脆不在node中运行还不行吗？我自己写个html页面，拿到浏览器中运行

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  
</body>
<!-- 
  type="module" 会默认产生跨域请求，而file协议并不支持。
  可以使用 vscode 插件 Live Server 来启动一个本地服务器
-->  
<script type="module" src="index.js"></script>
</html>
```

其实还是报错:

```shell
Failed to load resource: the server responded with a status of 404 (Not Found)
```

`404`已经说的很明显了，找不到`myModule`啊。

## CommonJS模块查找策略

CommonJS，最初用于Node.js，对于`require`语句引入的模块，采取以下查找策略：

1.  **文件模块**: 如果路径是一个相对路径（如`./module`）或绝对路径（如`/path/to/module`），Node.js会先尝试按照给出的路径查找文件。如果有相应的文件名直接匹配，则加载该文件；否则，会尝试添加`.js`、`.json`、`.node`等后缀名。
2.  **目录模块**: 如果路径是一个目录，Node.js会查找该目录下的`package.json`文件，并根据其`main`字段指定的文件名进行加载。如果没有`package.json`或`main`字段，Node.js会尝试加载目录下的`index.js`或`index.node`文件。
3.  **内置模块**: 如果模块名对应一个Node.js的内置模块（如`fs`，`http`），那么就直接返回该模块，不进行文件查找。
4.  **node\_modules查找**: 如果上述步骤都未能解析模块，Node.js会在当前文件夹的父目录中查找`node_modules`文件夹，并尝试在其中查找模块。这一过程会一直向上递归至文件系统的根目录。

## ESM模块查找策略

ESM（ECMAScript Modules），是ECMAScript的官方模块系统，用`import`和`export`语句来导入导出模块。其查找策略与CommonJS相似，但有以下区别：

1.  **文件扩展名**: 在ESM中，导入模块时必须指定文件的完整路径和扩展名（如`.js`、`.mjs`）。ESM不直接支持将一个目录作为导入路径的方式。如果你希望通过ESM导入一个目录下的模块，你需要指定目录中具体文件的路径，包括扩展名（如`import { something } from './someDir/index.js';`）
2.  **URL支持**: ESM支持直接通过URL导入模块。
3.  **node\_modules查找**: 在nodejs环境中，ESM支持从`node_modules`目录查找模块，查找逻辑与CommonJS相似，但更严格地遵守文件扩展名和路径的准确性。但是**注意在浏览器环境中，并不支持，必须要给上全路径**

`node_modules`第三方库模块的路径导入方式，也被称为`bare import`

## moduleResolution

在typescript5.x中，`moduleResolution`可以取值：

```shell
classic
node10/node
node16
nodenext
bundler
```

`classic`只是 `tsc`自身默认的模块寻找方式，但这个方式已经不常用了。这里就不纠结了

### node10/node

`tsc`会仿照早期 nodejs 的方式寻找模块。

简单来说，如果是相对路径，如果发现有文件，就会帮你补全`.js`后缀路径，如果没有，就再此查找有没有这个路径的文件夹，查找这个文件夹下的index.js文件

如果是`bare import`路径，那么就去查找`node_modules`路径，并且依次向上层追溯`node_modules`直到最顶层为止。

不过，需要注意的是，我们现在是typescript的配置，所以，这里又会有一些区别。

比如，在项目中，`/src/index.ts`相对路径引入`./myModule`(注意这其实还会受到`tsconfig.json`的配置`include`影响，以及`package.json`中一些其他配置的影响，这里就暂时不考虑了)

```shell
依次寻找:

/src/myModule.ts

/src/myModule.tsx

/src/myModule.d.ts

/src/myModule/package.json(访问 "types" 字段)

/src/myModule/index.ts

/src/myModule/index.tsx

/src/myModule/index.d.ts
```

这仅仅是相对路径的情况，如果是**bare import**引入第三方包的情况，就更加复杂，

```typescript
npm i axios
```

```typescript
import axios from "axios"
```

在module是ES6的情况下，如果没有指定`moduleResolution`这里就会报错，因为默认只是`classic`,我们最好指定为`moduleResolution:node`

```shell
Cannot find module 'axios'......
```

比如`/src/index.ts`引入`import axios from 'axios'`

```shell
/src/node_modules/axios.ts

/src/node_modules/axios.tsx

/src/node_modules/axios.d.ts

/src/node_modules/axios/package.json(访问"types"字段)

/src/node_modules/@types/axios.d.ts

/src/node_modules/axios/index.ts

/src/node_modules/axios/index.tsx

/src/node_modules/axios/index.d.ts

如果当前目录没找到，继续向上再来一次

/node_modules/axios.ts

/node_modules/axios.tsx

/node_modules/axios.d.ts

/node_modules/axios/package.json(访问"types"字段)

/node_modules/@types/axios.d.ts

/node_modules/axios/index.ts

/node_modules/axios/index.tsx

/node_modules/axios/index.d.ts

如果当前目录没找到，继续向上再来一次......
......
```

> **当然，你一定要清楚两件事情**：
>
> **1、相对路径在`.ts`代码中不报错，不一定在`.js`代码中就能运行**
>
> 我们现在配置的`tsconfig.json`是关联的typescript的编译环境，也就是说，确保在typescript的环境中不会报出错误，但是并不是说编译成js文件之后就是一定正确，能在node环境中直接运行的代码。
>
> 比如，如果设置为`module:ES6`，`moduleResolution:node`，这在编写typescript代码的时候确实可能没有什么问题，当模块的后缀名没有写的时候，不会有提示。如果我们是在有打包器的环境中，这不是什么问题。但是现在我们是直接在node环境中，当编译为`.js`代码之后，会找不到不带具体后缀的路径模块。
>
> 这就是我们上面说的typescript不会去处理模块说明符，其实要追根究底原因也很简单，那是因为早期 nodejs 是不支持 esModule 风格的代码，当然tsc在编译的时候，就不会对引用的路径自动做调整
>
> 所以，**为了减少歧义，如果`moduleResolution:node`，那么`module`字段最好要设置为`CommonJS`**
>
> **2、我们通过`.ts`关联的都是`.ts`或者`.d.ts`文件**
>
> 我们可能有时候会习惯性的认为当我按住**ctrl（command）+ 左键点击**的时候，就应该进入程序的具体实现中，但是，你会发现，大多数我们点击过去，进入的都是类型声明文件中，特别是在第三方包中，一是因为typescript的模块解析就是只找`.ts`和`.d.ts`文件，另外就是很多第三方包都是`.js+.d.ts类型声明文件`的方式，所以我们一般关联过去的都是`index.d.ts`文件，当然甚至有时候我们进入的是[DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)的@types文件夹

### Node16 or NodeNext

`tsc`按照新版本 node 的方式寻找模块。

新 `node` 下，`esModule` 和 `commonJS` 都是支持的。

所以，这里解释起来就费劲了...因为需要区分两种不同的`module`取值的情况，因此，**在最新版本的typescript中，就直接做出了限定，如果`moduleResolution`的值是`Node16` 或者 `NodeNext`，那么`module`也只能在这两个值中选择**

而且，由于`Node16` or `NodeNext`是支持ESM的，所以，无论是commonjs还是es module，**如果没有跟随后缀，会直接提示错误**，（**注意：package.json文件中配置了"type": "module"会有如下提示**）：

```shell
import { show } from "./myModule"; // error

Relative import paths need explicit file extensions in ECMAScript imports when '--moduleResolution' is 'node16' or 'nodenext'. Did you mean './myModule.js'?
```

所以，我们必须给上后缀，但是，根据我们理所应当的想法，这里加后缀的话，要加也应该是`./myModule.ts`，但是加上`.ts`后缀之后，同样报错：

```shell
An import path can only end with a '.ts' extension when 'allowImportingTsExtensions' is enabled.ts(5097)
```

意思是让你加上`allowImportingTsExtensions:true`，但是在tsconfig.json中加上这个属性同样报错：

```shell
Option 'allowImportingTsExtensions' can only be used when either 'noEmit' or 'emitDeclarationOnly' is set.
```

意思是`allowImportingTsExtensions`这个属性，只能在`noEmit`或者`emitDeclarationOnly`属性为true的时候才能起作用。

`"noEmit":true`意思是不要生成`.js`文件

`"emitDeclarationOnly":true`意思是只生成`.d.ts`类型声明文件，不生成`.js`文件，当然这个属性还依赖于`"declaration": true`要打开

无论怎么样，也就是说，你要在模块引入中加上`.ts`后缀不是不行，但是不要生成`.js`文件，因为很容易造成误解。

所以，这里要加上后缀只能按照提示加上`./myModule.js`

**这是因为typescript的模块说明符只会原封不动的转译**，

### Typescript不会处理模块说明符

> **typescript不是也会编译.ts文件吗？typescript不会自动帮我们加上后缀吗？**
>
> **Typescript不会处理模块说明符**
>
> 是的，这个问题非常的关键，无论是Commonjs还是ESM，typescript并不会帮我们去转译任何的**模块说明符**(ESM模块化import xxx from后面的字符串，Commonjs中require里面的字符串)
>
> import { add } from **"./math.mjs"**;
>
> import { add } from **"./math.js"**;
>
> import { add } from **"./math.mts"**;
>
> import { add } from **"./math.ts"**;
>
> const math\_1 = require(**"./math.mjs"**);
>
> ......

也就是你写成`"./myModule.ts"`，编译出来的还是`"./myModule.ts"`这样在node环境中同样运行不了，而写的是 `''./myModule.js"` 输出的 还是 `"./myModule.js"`

虽然在一个ts文件中，突然引入了一个`.js`的后缀，你会感觉有点突兀，但是其实这正是typescript处于类型安全的一个考虑。毕竟我们还能通过`outdir`属性去`.js`配置生成之后的路径。考虑到输出文件中的模块说明符将与输入文件中的模块说明符相同的约束， 正好验证了输出文件和输入文件的类型分配地址是统一的。

### main/module/unpkg/types与exports

其他的模块解析过程`Node16` or `NodeNext`与`node`的方式基本一致，只不过新支持了在`package.json`文件的新的字段`exports`。

当然要理解`exports`，首先要理解\*\*`main`/`module`/`unpkg`/`types`\*\*

先看看axios中\*\*[package.json](https://cdn.jsdelivr.net/npm/axios@1.6.7/package.json)\*\*的声明：

```json
{
	"main": "index.js",
  "exports": {
    ".": {
      "types": {
        "require": "./index.d.cts",
        "default": "./index.d.ts"
      },
      "browser": {
        "require": "./dist/browser/axios.cjs",
        "default": "./index.js"
      },
      "default": {
        "require": "./dist/node/axios.cjs",
        "default": "./index.js"
      }
    },
    ......
  },
  "type": "module",
  "types": "index.d.ts",
  "jsdelivr": "dist/axios.min.js",
  "unpkg": "dist/axios.min.js",
  ......  
}
```

**`main`** 我们知道是指定程序入口的字段，它是 CommonJS 时代的产物，也是最古老且最常用的入口文件。

随着 ESM 且打包工具的发展，许多 package 会打包 N 份模块化格式进行分发，如 `antd` 既支持 `ESM`，也支持 `Commonjs`，这个时候就出现了\*\*`module`\*\*字段。上面的axios没有这个字段，可以看看其他的库：

[vue的package.json](https://cdn.jsdelivr.net/npm/vue@3.4.9/package.json)

[antd的package.json](https://cdn.jsdelivr.net/npm/antd@5.12.8/package.json)

如果使用 `import` 对该库进行导入，则首次寻找 `module` 字段引入，否则引入 `main` 字段。

也就是说，`module` 字段作为 `es module` 入口，`main` 字段作为 `commonjs` 入口。

当然，如果这个第三方包还想提供`CDN`的引用，还有一些比如\*\*`unpkg`**，**`jsdelivr`\*\*这样的字段。主要是指定方便网页直接引用的文件。

这些都是指定可运行的js文件，如果要指定类型文件，那就需要\*\*`types`\*\*字段

\*\*`exports`\*\*这个字段对我们来说是相当好用的，一个比较好的形容就是这个字段就像一把瑞士军刀，可以很灵活的来为不同的环境公开你的模块，同时限制对其内部部分的访问。所以这个字段还有一个称呼就是`export map`，意思是可以把你希望对外暴露的模块像使用map一样，很方便的进行映射。

不过`exports`里面的语法和细节还有很多，大部分情况下我们不需要去研究里面的细节，除非你现在就想自己去写一个库或者框架。大概看一下这些库的`exports`字段，大概也能了解，其实就是将不同环境的`.js`文件和`.d.ts`文件直接结合起来了，甚至可以指定子目录。

当然，对于我们现在来说，最重要的，其实是exports中指定的类型声明的优先级，是高于types中指定的类型声明的。

所以最后，我想说的是，`Node16` or `NodeNext`对比`node`的模块解析策略，也就是在解析模块在读取`package.json`的时候多了`exports`这一块，而`exports`读取的优先级高于`types`，如果我们引入是第三方包，大致模块解析过程如下：

```shell
/src/node_modules/axios.ts

/src/node_modules/axios.tsx

/src/node_modules/axios.d.ts

/src/node_modules/axios/package.json(优先访问"exports"字段，后访问"types"/"main"/"module"字段)

/src/node_modules/@types/axios.d.ts

/src/node_modules/axios/index.ts

/src/node_modules/axios/index.tsx

/src/node_modules/axios/index.d.ts

如果当前目录没找到，继续向上再来一次

/node_modules/axios.ts

/node_modules/axios.tsx

/node_modules/axios.d.ts

/node_modules/axios/package.json(优先访问"exports"字段，后访问"types"/"main"/"module"字段)

/node_modules/@types/axios.d.ts

/node_modules/axios/index.ts

/node_modules/axios/index.tsx

/node_modules/axios/index.d.ts

如果当前目录没找到，继续向上再来一次......
......
```

## 模块化-模块解析最佳实践

### bundler

`bundler` 是 TypeScript5.x 新增的一个模块解析策略，这其实是社区倒逼的标准，是对现实的妥协。

比如`vite`，声称是完全基于`ESM`的打包工具，但是为了用户方便，声明相对路径模块的时候却不要求写扩展名。这其实是和`ESM`的标准冲突的，但是这种做法是没有毛病的。本身用户之前已经习惯了在引入模块的时候不写后缀名，毕竟甚至好多程序员都已经把文件夹下写一个index.js当成标准了。

但是问题就出在现有的几个模块解析策略，都不能完美适配 `vite` + `typescript` + `esm` 的开发场景：

如果`moduleResolution:node`，对于esm支持不好

如果`moduleResolution:node16 / nodenext`，强制要求使用相对路径模块时必须写扩展名

`moduleResolution:node16 / nodenext`实际上算是typescript中完美的解决方案，但是在打包器环境中实在是非常尴尬。

所以才有了`moduleResolution:bundler`，目的就是告诉你，**模块解析就交给打包器了，typescript不再负责，而且不负责模块解析的话，由typescript去编译生成js文件就并不安全了**。

**而且选择bundler的话，module就只能是ESM相关的配置**

### 搭配 module 和 moduleResolution

说了这么多，关键是到底怎么配置这两个东西？

如果打算编写 commonJS 风格的 nodejs 程序，不支持解析`exports`字段：

```typescript
"module": "CommonJS"
"moduleResolution": "Node"
```

如果打算nodejs 程序支持比较新的内容，无论模块化`commonjs`还是`es module`选择：

```typescript
"module": "NodeNext"
"moduleResolution": "NodeNext"
```

当然，ESM需要设置 `package.json` 的`"type": "module"`，要么通过后缀区分.cjs, .mjs

如果在vite环境中：

```typescript
"module": "ESNext"
"moduleResolution": "Bundler"
```

如果在webpack相关的打包环境中：

```typescript
"module": "ESNext"
"moduleResolution": "node"
```

## 模块化-路径别名

## baseUrl与paths

这两个我们一般在打包器中常见，都是在设置路径别名的时候进行处理。比如：

```json
baseUrl:"./",
"paths": {
  "@/*": ["src/*"]
}
```

`baseUrl`:**设置解析非相对路径模块的基础地址**，默认是当前目录，

`pahts`:**路径映射**

也就是说，在我们的纯node环境的代码中，如果像下面这样的配置`module`和`moduleResolution`

```typescript
"module": "NodeNext"
"moduleResolution": "NodeNext"
```

那我们的导入是肯定要加上后缀的，不然要报错，但是我们可以使用`baseUrl`+`paths`来欺骗一下自己

```shell
"module": "NodeNext",
"moduleResolution": "NodeNext",
"baseUrl": "./",
"paths":{
  "@/*":["src/*.js"]
}    
```

我们在引入的时候，只需要像这样写：

```typescript
import { show } from "@/myModule";
```

同样也不会报错。

甚至于，你可以写成下面这样：

```shell
"module": "NodeNext",
"moduleResolution": "NodeNext", 
"baseUrl": "./",
"paths":{
  "*":["src/*.js"]
}
```

意味着，ts将会从当前目录进行查找，并且后续目录会自动映射为`src/*.js`，这样如果我们在界面上写成这样

```typescript
import {view} from "myModule"
import axios from "axios"; 
```

> 注意这样写只是保证TypeScript代码不报错而已，当编译成js文件之后，`"@/myModule"`还是会原封不动的被转译。 **TypeScript并不会处理模块说明符（也就是from "xxxx"）里面的内容** **如果想处理别名问题，需要结合paths和打包工具一起进行处理**

## 什么是类型声明文件

在前面的代码中，我们说从 `typescript` 编译到 `Javascript` 的过程中，类型消失了，比如下面的代码：

```typescript
const str = "hello";
type User = {
    id: number
    name: string
    show?: (id: number, name: string) => void
}

const u:User = {
    id:1,
    name:"张三",
    show(id,name){
        console.log(id,name)
    }
}

const users:Array<User> = [
    {id:1,name:"jack"},
    {id:2,name:"rose"}
]

function addUser(u:User){
    // todos...
    return true;
}

addUser(u);
```

**编译成javascript之后：**

```javascript
"use strict";
const str = "hello";
const u = {
    id: 1,
    name: "张三",
    show(id, name) {
        console.log(id, name);
    }
};
const users = [
    { id: 1, name: "jack" },
    { id: 2, name: "rose" }
];
function addUser(u) {
    // todos...
    return true;
}
addUser(u);
```

但是是真的消失了吗？其实并不是，如果大家留意之前我们在[Playground](https://www.typescriptlang.org/zh/play?#code/MYewdgzgLgBNBOMC8MBEALApgG2yVA3AFBQCeADpjAKoSaIoDeRMrMAlgCYBcMYArgFsARvRZswAQ0GZeCdmADm41hHQgA7gH5uACi7cBI+gBopM7vKUBKZAD4YANxBciAXyKhIsft1r1kGGY2Dh4ARhMVPmlZVEACfUBIOVRIkLVNfU4zGOtgkLYvCBBsTAA6PEUMrJlrKI8PAp86eAhuAEF4eElSAB5-eAcUAG0oxgMI81iAK0lgAGtUNxS2UZ4AJirY+BA6BaIAXSIAM34wYCh2cBhJTk4+3V8+nKiAemeYKBBObZKfqPhMKD8eBgd7wfiYYgea63Jr3awEIA)上编写代码，专门有一项就叫做`DTS`

你会发现，我们写的代码都自动转换成了typescript类型声明。

当然，这在我们的VS Code编辑器中也能生成的。只需要在`tsconfig.json`文件中加上相关配置即可

```diff
{
  "compilerOptions": {
    "target": "es2016",                                  
    "esModuleInterop": true,                             
    "forceConsistentCasingInFileNames": true,            
    "strict": true,                                      
    "skipLibCheck": true,
    "outDir": "./dist",
+    "declaration": true,
+    "declarationDir": "./types",                                 
  },
  "include": ["src/**/*"],
  "exclude": ["./node_modules", "./dist", "./types"]
}
```

运行`tsc`，最后生成：**\[文件名].d.ts**

```typescript
declare const str = "hello";
type User = {
    id: number;
    name: string;
    show?: (id: number, name: string) => void;
};
declare const u: User;
declare const users: Array<User>;
declare function addUser(u: User): boolean;
```

也就是说，类型并不是真的全部消失了，而是被放到了专门的类型声明文件里。

`.d.ts`结尾的文件，就是类型声明文件。`d`的含义就是`declaration`

其实`typescript`本身就包含**两种文件类型**

1、`.ts`文件：既包含类型信息，又包含可执行代码，可以被编译成`.js`文件后执行，主要是我们编写文件代码的地方

2、`.d.ts`文件：只包含类型信息的类型声明文件，不会被编译成`.js`代码，仅仅提供类型信息，所以类型文件的用途就是提供类型信息

## 类型声明文件的来源

类型声明文件主要有以下三种来源。

*   TypeScript 编译器自动生成。
*   TypeScript 内置类型文件。
*   外部模块的类型声明文件，需要自己安装。

### 自动生成

只要使用编译选项`declaration`，编译器就会在编译时自动生成单独的类型声明文件。

下面是在`tsconfig.json`文件里面，打开这个选项。

```typescript
{
  "compilerOptions": {
    "declaration": true
  }
}
```

[declaration](https://www.typescriptlang.org/tsconfig#declaration)这个属性还有其他两个属性有强关联：

*   [`declarationDir`](https://www.typescriptlang.org/tsconfig#declarationDir)：指定生成的声明文件`d.ts`的输出目录

*   [`emitDeclarationOnly`](https://www.typescriptlang.org/tsconfig#emitDeclarationOnly)：只输出 `d.ts` 文件，不输出 JavaScript 文件

*   [`declarationMap`](https://www.typescriptlang.org/tsconfig#declarationMap)：为 `d.ts` 文件创建源映射

### 内置声明文件

安装 TypeScript 语言时，会同时安装一些内置的类型声明文件，主要是内置的全局对象（JavaScript 语言接口和运行环境 API）的类型声明。这也就是为什么`string`，`number`等等基础类型，Javascript的api直接就有类型提示的原因

内置声明文件位于 TypeScript 语言安装目录的`lib`文件夹内

![image-20240102214329416](./assets/image-20240102214329416.png)

这些内置声明文件的文件名统一为**lib.\[description].d.ts**的形式，其中`description`部分描述了文件内容。比如，`lib.dom.d.ts`这个文件就描述了 DOM 结构的类型。

如果想了解对应的全局对象类型接口，可以去查看这些内置声明文件。

`tsconfig.json`中的配置`target`和`lib`其实就和内置声明文件是有关系的。TypeScript 编译器会自动根据编译目标`target`的值，加载对应的内置声明文件，默认不需要特别的配置。我们也可以指定加载哪些内置声明文件，自定义配置`lib`属性即可:

```typescript
"lib":["es2020","dom","dom.iterable"]
```

> **为什么我们没有安装typescript之前也有提示？**
>
> 这是由于我们的`VS Code`等IDE工具在安装或者更新的时候，已经内置了typescript的lib。一般在`你的VS Code安装路径` -> `resources` -> `app` -> `extensios` -> `node_modules` -> `typescript` 下
>
> 如果你的`VS Code`一直没有升级，就有可能导致本地`VS Code`的`typescript`版本跟不上的情况，如果你的项目目录下，也安装的的有typescript，我们是可以进行切换的。
>
> 在`VS Code`中使用快捷键`ctrl(command) + shift + P`，输入`TypeScript`
>
> ![image-20240102215331260](./assets/image-20240102215331260.png)
>
> 选择`Select Typescript Version...`
>
> ![image-20240102215516047](./assets/image-20240102215516047.png)
>
> 你可以选择使用`VS Code`版本还是项目工作区的版本

### 外部类型声明文件

如果项目中使用了外部的某个第三方库，那么就需要这个库的类型声明文件。这时又分成三种情况了。

**1、第三方库自带了类型声明文件**

**2、社区制作的类型声明文件**

**3、没有类型声明文件**

没有类型声明这个很容易理解，我们现在不纠结这种情况，而且大多数情况下，我们也不应该去纠结他，关键是1,2两点是什么意思？其实我们下载两个常用的第三方库就能很明显的看出问题。

```shell
npm i axios lodash
```

> 注意：引入模块之前，涉及到模块的查找方式，因此在tsconfig.json中需要配置\*\*[module](https://www.typescriptlang.org/tsconfig#module)\*\*
>
> 对于现代 **Node.js 项目**，我们可以配置`nodenext`，注意这个配置会影响下面三个配置：
>
> ```typescript
> "moduleResolution": "nodenext",
> "esModuleInterop": true,
> "target": "esnext",
> ```
>
> 当然，**具体模块化的配置，不同的环境要求是不一样的，有一定的区别**，比如是nodejs环境，还是webpack的打包环境，或者说是在写一个第三方库的环境，对于模块化的要求是不一样的。而且还涉及到模块化解析方式等问题。这里就先不详细深入讲解了
>
> 我们先简单配置为`nodenext`即可

引入相关模块：

![image-20240103104705896](./assets/image-20240103104705896.png)

其实打开这两个库的源代码就能发现问题，axios是有`.d.ts`文件的，而lodash没有，也就是说根本没有类型声明，那当然就和提示的错误一样，无法找到模块的声明文件。

第三方库如果没有提供类型声明文件，社区往往会提供。TypeScript 社区主要使用 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)，各种类型声明文件都会提交到那里，已经包含了几千个第三方库。上面代码提示的错误，其实就是让我们到`@types`名称空间去下载lodash对应的类型声明，如果存在的话。当然，你也可以到[npm](https://www.npmjs.com/\~types)上进行搜索。几乎你知道的所有较大的库，都会在上面找到，所以一般来说也要下载或者搜索都比较简单，`@types`开头，`/`后面加上**第三方库原来的名字**即可，比如：

`@types/lodash`，`@types/jquery`，`@types/node`，`@types/react`，`@types/react-dom`等等

```typescript
npm i --save-dev @types/lodash
```

```typescript
import lodash from 'lodash'

const result = lodash.add(1, 2);
console.log(result)
```

![image-20240103120656959](./assets/image-20240103120656959.png)

默认情况下，typescript会从`node_modules/@types`文件夹下导入所有类型声明至全局空间，（需要注意只会导入script文件中的声明至全局空间，module文件对全局空间是隐藏的）。

可以通过[typeRoots](https://www.typescriptlang.org/tsconfig#typeRoots)选项设置一系列为文件路径，指示typescript从哪些地方导入类型信息，默认值为`node_modules/@types`。不用纠结，一般人不会去改动这个配置，只不过如果你希望往里面添加新的配置路径，别忘记把默认的`node_modules/@types`加上。

其实，nodejs本身也没有TypeScript的类型声明，因此你会发现在`.ts`文件中直接引入nodejs相关的模块同样会报错

```typescript
import path from "path"; // error 找不到模块"path"或其相应的类型声明
```

同样，我们直接在[DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)下载即可

```typescript
npm i @types/node -D
```

## 类型声明文件的用途

我们自己当然也能编写类型声明文件，但是声明文件`.d.ts`大多数时候是第三方库一起使用的，我们写代码教学阶段在nodejs环境下，单独去声明`.d.ts`文件没有太大的意义，首先大家要知道这个问题。所以，要使用`.d.ts`声明文件的场景一般是：

1、自己写了一个主要是Javascript代码的第三方库，需要给这写Javascript代码加上类型声明，以便用户使用的时候可以得到类型声明，方便调用API。

2、自己下载了别人写的第三方库，但是没有typescript类型声明，在社区 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)中也没有找到对应的类型声明，但是我们一定要用这个库，可以手动为这个库添加一些简单的类型声明，以免我们自己项目在使用这个第三方库没有类型声明报出错误提示。

3、在做应用项目的时候，需要补充一些全局的类型声明的时候，我们可能需要自己动手写`.d.ts`文件，其实这种情况大多数还是和第2点有关系

所以大家首先要明白类型声明文件使用的场景，我们再来说怎么去使用它。

## 编写类型声明文件

从之前`tsc`编译自动生成的`.d.ts`文件就能看出，大多使用`declare`关键字进行声明。

`declare`关键字用于告诉TypeScript编译器：某个变量、常量、函数或类已经存在，即使它在当前文件中没有定义。这是一种类型声明的方式，允许你在不提供具体实现的情况下，定义一个变量的类型。

它只是通知编译器某个类型是存在的，不用给出具体实现。而且，最重要的，**`declare`关键字修饰的只要不在模块文件中都是全局声明**，也就是在文件`.d.ts`文件中声明之后，后续就直接可用了，不用再进行导入等这些操作

> **注意：只要声明文件中出现顶层的 `import` 或 `export`，那么这个声明文件就会被当做模块**，模块中所有的声明都是局部变量或局部类型，必须 `export` 导出后，才能在其他文件中 `import` 导入使用。

`declare` 关键字可以描述以下类型。

*   变量（const、let、var 命令声明）
*   type 或者 interface 命令声明的类型
*   class
*   enum
*   函数（function）
*   模块（module）
*   命名空间（namespace）

**注意1：TS编译器会处理 tsconfig.json 的 [file](https://www.typescriptlang.org/tsconfig#files)、[include](https://www.typescriptlang.org/tsconfig#include)、[exclude](https://www.typescriptlang.org/tsconfig#exclude)对应目录下的所有 `.d.ts` 文件**

**注意2：如果`.d.ts`类型声明文件和可执行的`.ts`文件在同一目录下，文件名不能同名**

```typescript
//types.d.ts
declare var num: number;
declare let str1: string;
declare const str2 = "hello";

declare function power(a: number, b: number): number

type FnAdd = (a: number, b: number) => number

interface User  { 
  id: number
  name: string
}

declare module "foo" { 
  export var bar: number;
  export function baz(a: number): string;
}
```

**具体调用：**

```typescript
import { bar, baz } from "foo";

console.log(num);
console.log(str1);
console.log(str2);
const p = power(1, 2);

console.log(bar);
baz(10);

// 上面的代码在TS中并不会报错，因为在类型声明文件中已经声明了
// 但是并不能执行，因为运行时少了具体的实现
// 其实应该还有一个具体实现js文件，比如第三方引入的power函数的具体实现

const add: FnAdd = (a, b) => a + b;

const uu: User = {
  id: 1,
  name: "张三"
}
```

### declare module

`declare module`，应该算类型声明中的语法，它的作用其实在一般的工作场景中我们都是用来对模块声明进行增强的。

如果还不知道上面说的这段是什么意思，我们可以使用第三方库来模拟一下，比如我们导入了lodash库，但是他没有类型声明，我们之前已经通过`@types/lodash`导入了类型声明，如果没有这个类型声明的话，我们完全也能自己去声明`.d.ts`文件，简单的屏蔽模块导入错误即可

```typescript
//lodash.d.ts
declare module "lodash" { 
  export function add(a: number, b: number): number;
  export function ceil(n: number, precision?: number): number;
}
```

还比如我们在实际工作中经常可能遇到找不到图片模块的问题:

```typescript
import notFound from "./assert/404.png";

找不到模块“./assert/404.png”或其相应的类型声明。ts(2307)
```

这时，我们就可以在声明文件中处理这种模块的声明

```typescript
declare module "*.png" {
  const src: string;
  export default src;
}
```

其他后缀名的图片，甚至是css，你想以模块化的方式引入都可以用这个方式。

不过需要注意的是，这种方式用到了通配符`*`，所以仅仅相当于告诉了ts，遇到了这种后缀的模块化引入就别报错了，但是并不会去验证路径到底是否正确。

### declare namespace

`namespace` 是 ts 早期时为了解决模块化而创造的关键字，中文称为命名空间。

由于历史遗留原因，在早期还没有 ES6 的时候，ts 提供了一种模块化方案，使用 `module` 关键字表示内部模块。但由于后来 ES6 也使用了 `module` 关键字，ts 为了兼容 ES6，使用 `namespace` 替代了自己的 `module`，更名为命名空间。

随着 ES6 的广泛应用， `namespace`其实失去了原本的功能，有一些公司或者项目，可能会使用namespace拿来作为命名的区分。

比如，我们平时在业务系统中，一个比较常用的用法就是用**namespace**作为命名划分以免出现同名的情况，特别是在封装**api**类型的时候

```typescript
export namespace User {
  export interface Address { 
    province: string,
    city: string
  }
  export interface UserInfo { 
    _id: string;
    address: Address;
    age: number;
    loginId: string;
    loginPwd: string;
    loves: string[];
    name: string;
  }
}
```

### declare global

如果我们希望定义全局类型，那么就必须放在非模块文件中，简单来说就是文件首位不能出现`import`或者`export`，当然，如果当前文件已经是一个模块，但是希望导出一个全局类型，那么可以使用全局声明模块`declare global`，也就是说一般语法像下面这个样子：

```typescript
// global.d.ts
export {}

declare global{
  interface User { 
    id: number
    name: string
  }
}

// 使用:index.ts
let u: User = {
  id: 1,
  name: "typescript"
};
```

其实这样声明和之前在文件中直接写interface是一个意思，但是，约定俗称的，这样去声明全局模块看起来更加的规范明确，而且也没有必须要在非模块化文件中的这样的硬性要求。

所以，如果我们希望定义一些全局类型，更加推荐的是写在`declare global`中，特别是对原生代码类型的扩展。

比如我们要给全局类型String的原型上添加类型，就可以使用`declare global`去进行扩展

```typescript
// global.d.ts
export {};

declare global {
  interface String {
    prependHello(): string;
  }
}
```

`interface String`在是`lib.es5.d.ts`中有声明

使用：

```typescript
if (!String.prototype.prependHello) { 
  String.prototype.prependHello = function () {
    return "Hello, " + this;
  };
}

console.log("typescript".prependHello());
```

比如，我们还可以扩展原生的Array中的方法

```typescript
// global.d.ts
export {};

declare global {
  interface String {
    prependHello(): string;
  }

  interface Array<T> {
    removeLast(): T[];
  } 
}
```

使用：

```typescript
// index.ts
if (!String.prototype.prependHello) { 
  String.prototype.prependHello = function () {
    return "Hello, " + this;
  };
}

console.log("typescript".prependHello());

if (!Array.prototype.removeLast) {
  Array.prototype.removeLast = function () {
    this.pop();
    return this;
  };
}

const arr = ['a', 'b', 'c'];

console.log(arr.removeLast());
```

正如前面所说，大家需要留意，**如果类型声明文件中出现了`import`或者`export`等关键字，那么就会认为这个文件是一个模块声明，那么文件中所有使用declare声明的类型就自动变为了局部声明**

```typescript
export {}
```

## 声明合并

我们知道接口是可以声明合并的，但其实声明合并其实是TS中一个比较重要的特性，因此并不是接口所独有的。当然，我们一般用的较多的也就仅仅是接口的声明合并。其他的声明合并其实用的很少，滥用反而会引起混乱。这里列举了表格，表明哪些是可以声明合并的。

|      | 值 | 类 | 枚举 | 函数 | 类型别名 | 接口 | 命名空间 | 模块 |
| ---- | - | - | -- | -- | ---- | -- | ---- | -- |
| 值    | 否 | 否 | 否  | 否  | 是    | 是  | 否    | -  |
| 类    | - | 否 | 否  | 否  | 否    | 是  | 是    | -  |
| 枚举   | - | - | 是  | 否  | 否    | 否  | 是    | -  |
| 函数   | - | - | -  | 否  | 是    | 是  | 是    | -  |
| 类型别名 | - | - | -  | -  | 否    | 否  | 是    | -  |
| 接口   | - | - | -  | -  | -    | 是  | 是    | -  |
| 命名空间 | - | - | -  | -  | -    | -  | 是    | -  |
| 模块   | - | - | -  | -  | -    | -  | 是    | 是  |

## 三斜线指令

当我们在编写一个全局声明文件但又依赖其他声明文件时，文件内不能出现 `import` 去导入其他声明文件的声明，此时就可以通过三斜线指令来引用其他的声明文件。

三斜线指令本质上就是一个自闭合的 XML 标签，其语法大致如下：

```typescript
/// <reference path="./xxx.d.ts" />
/// <reference types="node" />
/// <reference lib="es2017.string" />
```

可以看出来，三斜线其实也是一种注释语句，只不过在原有注释两条斜线 `//` 的基础上多写一条变成了三斜线 `///` , 之后通过 `<reference />` 来引用另一个声明文件。TS 解析代码时看到这样的注释就知道我们是要引用其他声明文件了。

三个参数，代表三种不同的指令引用。

*   path
*   types
*   lib

**它们的区别是：`path` 用于声明对另一个文件的依赖，`types` 用于声明对另一个库的依赖，而`lib`用于声明对内置库的依赖**

> 全局声明文件不是全局都能用吗？为什么还需要引用？
>
> 注意我们前面说明`.d.ts`文件的**注意事项**，**TS编译器会处理 tsconfig.json 的 file、include、exclude对应目录下的所有 `.d.ts` 文件**
>
> 也就是说，如果在自己的项目中，出现了tsconfig.json声明之外的`.d.ts`文件是引用不了的。
>
> 另外，还有可能是我们需要引用其他第三方库的`.d.ts`文件
>
> 还有一种可能就是在第三方库或者特别是`DefinitelyTyped`中，`.d.ts`文件中的内容过多，为了更明显的区分不同的内容，会将文件中的内容拆分，然后再使用三斜线指令进行引用即可

**我们可以模拟一下这个场景：**

在`tsconfig.json`文件中，配置的`"include": ["src/**/*"]`。如果新建一个`.d.ts`文件在另外的目录，就解析不了这个文件。比如我们在根目录下创建新的目录`lib/index.d.ts`

```typescript
interface Student { 
  id: number
  name: string
}

type Level = "plain" | "silver" | "gold" | "platinum" | "diamond"
```

然后在`src/types.d.ts`中要使用`Student`和`Level`类型，现在这样是发现不了这两个类型的。

```typescript
/// <reference path="../lib/index.d.ts" />

interface User {
  id: number;
  name: string;
  level?: Level;
}
type showStudent = (stu: Student) => void;
```

使用三斜线指令之后，顺利找到类型。

> **注意：三斜线指令只能用在文件的头部**，如果用在其他地方，会被当作普通的注释。另外，若一个文件中使用了三斜线命令，那么在**三斜线指令之前只允许使用单行注释、多行注释和其他三斜线命令**，否则三斜杠命令也会被当作普通的注释。

我们也可以引入一下其他第三方库的`.d.ts`文件，比如我们可以引入vite，看看vite中的声明文件

```typescript
npm i vite
```

> **注意：** `vite`版本已经更新到5.0+了，需要nodejs版本18以上，如果nodejs版本跟不上，可以引入vite4.0+，
>
> ```typescript
> npm i vite@4
> ```

我们可以在自己的类型声明文件中，使用三斜线指令，引入一下vite中的类型

```typescript
/// <reference types="vite/client" />

type A = CSSModuleClasses
type B = ImportMeta["env"]
```

其实，`reference types` 也是有索引规则的，首先会在`node_modules`的`@types`下查找，没有的话，然后才到同名项目下查找，和nodejs的模块查找规则很类型，具体关于模块查找解析的内容这里就不展开了

## 什么是类型声明文件

在前面的代码中，我们说从 `typescript` 编译到 `Javascript` 的过程中，类型消失了，比如下面的代码：

```typescript
const str = "hello";
type User = {
    id: number
    name: string
    show?: (id: number, name: string) => void
}

const u:User = {
    id:1,
    name:"张三",
    show(id,name){
        console.log(id,name)
    }
}

const users:Array<User> = [
    {id:1,name:"jack"},
    {id:2,name:"rose"}
]

function addUser(u:User){
    // todos...
    return true;
}

addUser(u);
```

**编译成javascript之后：**

```javascript
"use strict";
const str = "hello";
const u = {
    id: 1,
    name: "张三",
    show(id, name) {
        console.log(id, name);
    }
};
const users = [
    { id: 1, name: "jack" },
    { id: 2, name: "rose" }
];
function addUser(u) {
    // todos...
    return true;
}
addUser(u);
```

但是是真的消失了吗？其实并不是，如果大家留意之前我们在[Playground](https://www.typescriptlang.org/zh/play?#code/MYewdgzgLgBNBOMC8MBEALApgG2yVA3AFBQCeADpjAKoSaIoDeRMrMAlgCYBcMYArgFsARvRZswAQ0GZeCdmADm41hHQgA7gH5uACi7cBI+gBopM7vKUBKZAD4YANxBciAXyKhIsft1r1kGGY2Dh4ARhMVPmlZVEACfUBIOVRIkLVNfU4zGOtgkLYvCBBsTAA6PEUMrJlrKI8PAp86eAhuAEF4eElSAB5-eAcUAG0oxgMI81iAK0lgAGtUNxS2UZ4AJirY+BA6BaIAXSIAM34wYCh2cBhJTk4+3V8+nKiAemeYKBBObZKfqPhMKD8eBgd7wfiYYgea63Jr3awEIA)上编写代码，专门有一项就叫做`DTS`

你会发现，我们写的代码都自动转换成了typescript类型声明。

当然，这在我们的VS Code编辑器中也能生成的。只需要在`tsconfig.json`文件中加上相关配置即可

```diff
{
  "compilerOptions": {
    "target": "es2016",                                  
    "esModuleInterop": true,                             
    "forceConsistentCasingInFileNames": true,            
    "strict": true,                                      
    "skipLibCheck": true,
    "outDir": "./dist",
+    "declaration": true,
+    "declarationDir": "./types",                                 
  },
  "include": ["src/**/*"],
  "exclude": ["./node_modules", "./dist", "./types"]
}
```

运行`tsc`，最后生成：**\[文件名].d.ts**

```typescript
declare const str = "hello";
type User = {
    id: number;
    name: string;
    show?: (id: number, name: string) => void;
};
declare const u: User;
declare const users: Array<User>;
declare function addUser(u: User): boolean;
```

也就是说，类型并不是真的全部消失了，而是被放到了专门的类型声明文件里。

`.d.ts`结尾的文件，就是类型声明文件。`d`的含义就是`declaration`

其实`typescript`本身就包含**两种文件类型**

1、`.ts`文件：既包含类型信息，又包含可执行代码，可以被编译成`.js`文件后执行，主要是我们编写文件代码的地方

2、`.d.ts`文件：只包含类型信息的类型声明文件，不会被编译成`.js`代码，仅仅提供类型信息，所以类型文件的用途就是提供类型信息

## 类型声明文件的来源

类型声明文件主要有以下三种来源。

*   TypeScript 编译器自动生成。
*   TypeScript 内置类型文件。
*   外部模块的类型声明文件，需要自己安装。

### 自动生成

只要使用编译选项`declaration`，编译器就会在编译时自动生成单独的类型声明文件。

下面是在`tsconfig.json`文件里面，打开这个选项。

```typescript
{
  "compilerOptions": {
    "declaration": true
  }
}
```

[declaration](https://www.typescriptlang.org/tsconfig#declaration)这个属性还有其他两个属性有强关联：

*   [`declarationDir`](https://www.typescriptlang.org/tsconfig#declarationDir)：指定生成的声明文件`d.ts`的输出目录

*   [`emitDeclarationOnly`](https://www.typescriptlang.org/tsconfig#emitDeclarationOnly)：只输出 `d.ts` 文件，不输出 JavaScript 文件

*   [`declarationMap`](https://www.typescriptlang.org/tsconfig#declarationMap)：为 `d.ts` 文件创建源映射

### 内置声明文件

安装 TypeScript 语言时，会同时安装一些内置的类型声明文件，主要是内置的全局对象（JavaScript 语言接口和运行环境 API）的类型声明。这也就是为什么`string`，`number`等等基础类型，Javascript的api直接就有类型提示的原因

内置声明文件位于 TypeScript 语言安装目录的`lib`文件夹内

![image-20240102214329416](./assets/image-20240102214329416.png)

这些内置声明文件的文件名统一为**lib.\[description].d.ts**的形式，其中`description`部分描述了文件内容。比如，`lib.dom.d.ts`这个文件就描述了 DOM 结构的类型。

如果想了解对应的全局对象类型接口，可以去查看这些内置声明文件。

`tsconfig.json`中的配置`target`和`lib`其实就和内置声明文件是有关系的。TypeScript 编译器会自动根据编译目标`target`的值，加载对应的内置声明文件，默认不需要特别的配置。我们也可以指定加载哪些内置声明文件，自定义配置`lib`属性即可:

```typescript
"lib":["es2020","dom","dom.iterable"]
```

> **为什么我们没有安装typescript之前也有提示？**
>
> 这是由于我们的`VS Code`等IDE工具在安装或者更新的时候，已经内置了typescript的lib。一般在`你的VS Code安装路径` -> `resources` -> `app` -> `extensios` -> `node_modules` -> `typescript` 下
>
> 如果你的`VS Code`一直没有升级，就有可能导致本地`VS Code`的`typescript`版本跟不上的情况，如果你的项目目录下，也安装的的有typescript，我们是可以进行切换的。
>
> 在`VS Code`中使用快捷键`ctrl(command) + shift + P`，输入`TypeScript`
>
> ![image-20240102215331260](./assets/image-20240102215331260.png)
>
> 选择`Select Typescript Version...`
>
> ![image-20240102215516047](./assets/image-20240102215516047.png)
>
> 你可以选择使用`VS Code`版本还是项目工作区的版本

### 外部类型声明文件

如果项目中使用了外部的某个第三方库，那么就需要这个库的类型声明文件。这时又分成三种情况了。

**1、第三方库自带了类型声明文件**

**2、社区制作的类型声明文件**

**3、没有类型声明文件**

没有类型声明这个很容易理解，我们现在不纠结这种情况，而且大多数情况下，我们也不应该去纠结他，关键是1,2两点是什么意思？其实我们下载两个常用的第三方库就能很明显的看出问题。

```shell
npm i axios lodash
```

> 注意：引入模块之前，涉及到模块的查找方式，因此在tsconfig.json中需要配置\*\*[module](https://www.typescriptlang.org/tsconfig#module)\*\*
>
> 对于现代 **Node.js 项目**，我们可以配置`nodenext`，注意这个配置会影响下面三个配置：
>
> ```typescript
> "moduleResolution": "nodenext",
> "esModuleInterop": true,
> "target": "esnext",
> ```
>
> 当然，**具体模块化的配置，不同的环境要求是不一样的，有一定的区别**，比如是nodejs环境，还是webpack的打包环境，或者说是在写一个第三方库的环境，对于模块化的要求是不一样的。而且还涉及到模块化解析方式等问题。这里就先不详细深入讲解了
>
> 我们先简单配置为`nodenext`即可

引入相关模块：

![image-20240103104705896](./assets/image-20240103104705896.png)

其实打开这两个库的源代码就能发现问题，axios是有`.d.ts`文件的，而lodash没有，也就是说根本没有类型声明，那当然就和提示的错误一样，无法找到模块的声明文件。

第三方库如果没有提供类型声明文件，社区往往会提供。TypeScript 社区主要使用 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)，各种类型声明文件都会提交到那里，已经包含了几千个第三方库。上面代码提示的错误，其实就是让我们到`@types`名称空间去下载lodash对应的类型声明，如果存在的话。当然，你也可以到[npm](https://www.npmjs.com/\~types)上进行搜索。几乎你知道的所有较大的库，都会在上面找到，所以一般来说也要下载或者搜索都比较简单，`@types`开头，`/`后面加上**第三方库原来的名字**即可，比如：

`@types/lodash`，`@types/jquery`，`@types/node`，`@types/react`，`@types/react-dom`等等

```typescript
npm i --save-dev @types/lodash
```

```typescript
import lodash from 'lodash'

const result = lodash.add(1, 2);
console.log(result)
```

![image-20240103120656959](./assets/image-20240103120656959.png)

默认情况下，typescript会从`node_modules/@types`文件夹下导入所有类型声明至全局空间，（需要注意只会导入script文件中的声明至全局空间，module文件对全局空间是隐藏的）。

可以通过[typeRoots](https://www.typescriptlang.org/tsconfig#typeRoots)选项设置一系列为文件路径，指示typescript从哪些地方导入类型信息，默认值为`node_modules/@types`。不用纠结，一般人不会去改动这个配置，只不过如果你希望往里面添加新的配置路径，别忘记把默认的`node_modules/@types`加上。

其实，nodejs本身也没有TypeScript的类型声明，因此你会发现在`.ts`文件中直接引入nodejs相关的模块同样会报错

```typescript
import path from "path"; // error 找不到模块"path"或其相应的类型声明
```

同样，我们直接在[DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)下载即可

```typescript
npm i @types/node -D
```

## 类型声明文件的用途

我们自己当然也能编写类型声明文件，但是声明文件`.d.ts`大多数时候是第三方库一起使用的，我们写代码教学阶段在nodejs环境下，单独去声明`.d.ts`文件没有太大的意义，首先大家要知道这个问题。所以，要使用`.d.ts`声明文件的场景一般是：

1、自己写了一个主要是Javascript代码的第三方库，需要给这写Javascript代码加上类型声明，以便用户使用的时候可以得到类型声明，方便调用API。

2、自己下载了别人写的第三方库，但是没有typescript类型声明，在社区 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)中也没有找到对应的类型声明，但是我们一定要用这个库，可以手动为这个库添加一些简单的类型声明，以免我们自己项目在使用这个第三方库没有类型声明报出错误提示。

3、在做应用项目的时候，需要补充一些全局的类型声明的时候，我们可能需要自己动手写`.d.ts`文件，其实这种情况大多数还是和第2点有关系

所以大家首先要明白类型声明文件使用的场景，我们再来说怎么去使用它。

## 编写类型声明文件

从之前`tsc`编译自动生成的`.d.ts`文件就能看出，大多使用`declare`关键字进行声明。

`declare`关键字用于告诉TypeScript编译器：某个变量、常量、函数或类已经存在，即使它在当前文件中没有定义。这是一种类型声明的方式，允许你在不提供具体实现的情况下，定义一个变量的类型。

它只是通知编译器某个类型是存在的，不用给出具体实现。而且，最重要的，**`declare`关键字修饰的只要不在模块文件中都是全局声明**，也就是在文件`.d.ts`文件中声明之后，后续就直接可用了，不用再进行导入等这些操作

> **注意：只要声明文件中出现顶层的 `import` 或 `export`，那么这个声明文件就会被当做模块**，模块中所有的声明都是局部变量或局部类型，必须 `export` 导出后，才能在其他文件中 `import` 导入使用。

`declare` 关键字可以描述以下类型。

*   变量（const、let、var 命令声明）
*   type 或者 interface 命令声明的类型
*   class
*   enum
*   函数（function）
*   模块（module）
*   命名空间（namespace）

**注意1：TS编译器会处理 tsconfig.json 的 [file](https://www.typescriptlang.org/tsconfig#files)、[include](https://www.typescriptlang.org/tsconfig#include)、[exclude](https://www.typescriptlang.org/tsconfig#exclude)对应目录下的所有 `.d.ts` 文件**

**注意2：如果`.d.ts`类型声明文件和可执行的`.ts`文件在同一目录下，文件名不能同名**

```typescript
//types.d.ts
declare var num: number;
declare let str1: string;
declare const str2 = "hello";

declare function power(a: number, b: number): number

type FnAdd = (a: number, b: number) => number

interface User  { 
  id: number
  name: string
}

declare module "foo" { 
  export var bar: number;
  export function baz(a: number): string;
}
```

**具体调用：**

```typescript
import { bar, baz } from "foo";

console.log(num);
console.log(str1);
console.log(str2);
const p = power(1, 2);

console.log(bar);
baz(10);

// 上面的代码在TS中并不会报错，因为在类型声明文件中已经声明了
// 但是并不能执行，因为运行时少了具体的实现
// 其实应该还有一个具体实现js文件，比如第三方引入的power函数的具体实现

const add: FnAdd = (a, b) => a + b;

const uu: User = {
  id: 1,
  name: "张三"
}
```

### declare module

`declare module`，应该算类型声明中的语法，它的作用其实在一般的工作场景中我们都是用来对模块声明进行增强的。

如果还不知道上面说的这段是什么意思，我们可以使用第三方库来模拟一下，比如我们导入了lodash库，但是他没有类型声明，我们之前已经通过`@types/lodash`导入了类型声明，如果没有这个类型声明的话，我们完全也能自己去声明`.d.ts`文件，简单的屏蔽模块导入错误即可

```typescript
//lodash.d.ts
declare module "lodash" { 
  export function add(a: number, b: number): number;
  export function ceil(n: number, precision?: number): number;
}
```

还比如我们在实际工作中经常可能遇到找不到图片模块的问题:

```typescript
import notFound from "./assert/404.png";

找不到模块“./assert/404.png”或其相应的类型声明。ts(2307)
```

这时，我们就可以在声明文件中处理这种模块的声明

```typescript
declare module "*.png" {
  const src: string;
  export default src;
}
```

其他后缀名的图片，甚至是css，你想以模块化的方式引入都可以用这个方式。

不过需要注意的是，这种方式用到了通配符`*`，所以仅仅相当于告诉了ts，遇到了这种后缀的模块化引入就别报错了，但是并不会去验证路径到底是否正确。

### declare namespace

`namespace` 是 ts 早期时为了解决模块化而创造的关键字，中文称为命名空间。

由于历史遗留原因，在早期还没有 ES6 的时候，ts 提供了一种模块化方案，使用 `module` 关键字表示内部模块。但由于后来 ES6 也使用了 `module` 关键字，ts 为了兼容 ES6，使用 `namespace` 替代了自己的 `module`，更名为命名空间。

随着 ES6 的广泛应用， `namespace`其实失去了原本的功能，有一些公司或者项目，可能会使用namespace拿来作为命名的区分。

比如，我们平时在业务系统中，一个比较常用的用法就是用**namespace**作为命名划分以免出现同名的情况，特别是在封装**api**类型的时候

```typescript
export namespace User {
  export interface Address { 
    province: string,
    city: string
  }
  export interface UserInfo { 
    _id: string;
    address: Address;
    age: number;
    loginId: string;
    loginPwd: string;
    loves: string[];
    name: string;
  }
}
```

### declare global

如果我们希望定义全局类型，那么就必须放在非模块文件中，简单来说就是文件首位不能出现`import`或者`export`，当然，如果当前文件已经是一个模块，但是希望导出一个全局类型，那么可以使用全局声明模块`declare global`，也就是说一般语法像下面这个样子：

```typescript
// global.d.ts
export {}

declare global{
  interface User { 
    id: number
    name: string
  }
}

// 使用:index.ts
let u: User = {
  id: 1,
  name: "typescript"
};
```

其实这样声明和之前在文件中直接写interface是一个意思，但是，约定俗称的，这样去声明全局模块看起来更加的规范明确，而且也没有必须要在非模块化文件中的这样的硬性要求。

所以，如果我们希望定义一些全局类型，更加推荐的是写在`declare global`中，特别是对原生代码类型的扩展。

比如我们要给全局类型String的原型上添加类型，就可以使用`declare global`去进行扩展

```typescript
// global.d.ts
export {};

declare global {
  interface String {
    prependHello(): string;
  }
}
```

`interface String`在是`lib.es5.d.ts`中有声明

使用：

```typescript
if (!String.prototype.prependHello) { 
  String.prototype.prependHello = function () {
    return "Hello, " + this;
  };
}

console.log("typescript".prependHello());
```

比如，我们还可以扩展原生的Array中的方法

```typescript
// global.d.ts
export {};

declare global {
  interface String {
    prependHello(): string;
  }

  interface Array<T> {
    removeLast(): T[];
  } 
}
```

使用：

```typescript
// index.ts
if (!String.prototype.prependHello) { 
  String.prototype.prependHello = function () {
    return "Hello, " + this;
  };
}

console.log("typescript".prependHello());

if (!Array.prototype.removeLast) {
  Array.prototype.removeLast = function () {
    this.pop();
    return this;
  };
}

const arr = ['a', 'b', 'c'];

console.log(arr.removeLast());
```

正如前面所说，大家需要留意，**如果类型声明文件中出现了`import`或者`export`等关键字，那么就会认为这个文件是一个模块声明，那么文件中所有使用declare声明的类型就自动变为了局部声明**

```typescript
export {}
```

## 声明合并

我们知道接口是可以声明合并的，但其实声明合并其实是TS中一个比较重要的特性，因此并不是接口所独有的。当然，我们一般用的较多的也就仅仅是接口的声明合并。其他的声明合并其实用的很少，滥用反而会引起混乱。这里列举了表格，表明哪些是可以声明合并的。

|      | 值 | 类 | 枚举 | 函数 | 类型别名 | 接口 | 命名空间 | 模块 |
| ---- | - | - | -- | -- | ---- | -- | ---- | -- |
| 值    | 否 | 否 | 否  | 否  | 是    | 是  | 否    | -  |
| 类    | - | 否 | 否  | 否  | 否    | 是  | 是    | -  |
| 枚举   | - | - | 是  | 否  | 否    | 否  | 是    | -  |
| 函数   | - | - | -  | 否  | 是    | 是  | 是    | -  |
| 类型别名 | - | - | -  | -  | 否    | 否  | 是    | -  |
| 接口   | - | - | -  | -  | -    | 是  | 是    | -  |
| 命名空间 | - | - | -  | -  | -    | -  | 是    | -  |
| 模块   | - | - | -  | -  | -    | -  | 是    | 是  |

## 三斜线指令

当我们在编写一个全局声明文件但又依赖其他声明文件时，文件内不能出现 `import` 去导入其他声明文件的声明，此时就可以通过三斜线指令来引用其他的声明文件。

三斜线指令本质上就是一个自闭合的 XML 标签，其语法大致如下：

```typescript
/// <reference path="./xxx.d.ts" />
/// <reference types="node" />
/// <reference lib="es2017.string" />
```

可以看出来，三斜线其实也是一种注释语句，只不过在原有注释两条斜线 `//` 的基础上多写一条变成了三斜线 `///` , 之后通过 `<reference />` 来引用另一个声明文件。TS 解析代码时看到这样的注释就知道我们是要引用其他声明文件了。

三个参数，代表三种不同的指令引用。

*   path
*   types
*   lib

**它们的区别是：`path` 用于声明对另一个文件的依赖，`types` 用于声明对另一个库的依赖，而`lib`用于声明对内置库的依赖**

> 全局声明文件不是全局都能用吗？为什么还需要引用？
>
> 注意我们前面说明`.d.ts`文件的**注意事项**，**TS编译器会处理 tsconfig.json 的 file、include、exclude对应目录下的所有 `.d.ts` 文件**
>
> 也就是说，如果在自己的项目中，出现了tsconfig.json声明之外的`.d.ts`文件是引用不了的。
>
> 另外，还有可能是我们需要引用其他第三方库的`.d.ts`文件
>
> 还有一种可能就是在第三方库或者特别是`DefinitelyTyped`中，`.d.ts`文件中的内容过多，为了更明显的区分不同的内容，会将文件中的内容拆分，然后再使用三斜线指令进行引用即可

**我们可以模拟一下这个场景：**

在`tsconfig.json`文件中，配置的`"include": ["src/**/*"]`。如果新建一个`.d.ts`文件在另外的目录，就解析不了这个文件。比如我们在根目录下创建新的目录`lib/index.d.ts`

```typescript
interface Student { 
  id: number
  name: string
}

type Level = "plain" | "silver" | "gold" | "platinum" | "diamond"
```

然后在`src/types.d.ts`中要使用`Student`和`Level`类型，现在这样是发现不了这两个类型的。

```typescript
/// <reference path="../lib/index.d.ts" />

interface User {
  id: number;
  name: string;
  level?: Level;
}
type showStudent = (stu: Student) => void;
```

使用三斜线指令之后，顺利找到类型。

> **注意：三斜线指令只能用在文件的头部**，如果用在其他地方，会被当作普通的注释。另外，若一个文件中使用了三斜线命令，那么在**三斜线指令之前只允许使用单行注释、多行注释和其他三斜线命令**，否则三斜杠命令也会被当作普通的注释。

我们也可以引入一下其他第三方库的`.d.ts`文件，比如我们可以引入vite，看看vite中的声明文件

```typescript
npm i vite
```

> **注意：** `vite`版本已经更新到5.0+了，需要nodejs版本18以上，如果nodejs版本跟不上，可以引入vite4.0+，
>
> ```typescript
> npm i vite@4
> ```

我们可以在自己的类型声明文件中，使用三斜线指令，引入一下vite中的类型

```typescript
/// <reference types="vite/client" />

type A = CSSModuleClasses
type B = ImportMeta["env"]
```

其实，`reference types` 也是有索引规则的，首先会在`node_modules`的`@types`下查找，没有的话，然后才到同名项目下查找，和nodejs的模块查找规则很类型，具体关于模块查找解析的内容这里就不展开了

## 什么是类型声明文件

在前面的代码中，我们说从 `typescript` 编译到 `Javascript` 的过程中，类型消失了，比如下面的代码：

```typescript
const str = "hello";
type User = {
    id: number
    name: string
    show?: (id: number, name: string) => void
}

const u:User = {
    id:1,
    name:"张三",
    show(id,name){
        console.log(id,name)
    }
}

const users:Array<User> = [
    {id:1,name:"jack"},
    {id:2,name:"rose"}
]

function addUser(u:User){
    // todos...
    return true;
}

addUser(u);
```

**编译成javascript之后：**

```javascript
"use strict";
const str = "hello";
const u = {
    id: 1,
    name: "张三",
    show(id, name) {
        console.log(id, name);
    }
};
const users = [
    { id: 1, name: "jack" },
    { id: 2, name: "rose" }
];
function addUser(u) {
    // todos...
    return true;
}
addUser(u);
```

但是是真的消失了吗？其实并不是，如果大家留意之前我们在[Playground](https://www.typescriptlang.org/zh/play?#code/MYewdgzgLgBNBOMC8MBEALApgG2yVA3AFBQCeADpjAKoSaIoDeRMrMAlgCYBcMYArgFsARvRZswAQ0GZeCdmADm41hHQgA7gH5uACi7cBI+gBopM7vKUBKZAD4YANxBciAXyKhIsft1r1kGGY2Dh4ARhMVPmlZVEACfUBIOVRIkLVNfU4zGOtgkLYvCBBsTAA6PEUMrJlrKI8PAp86eAhuAEF4eElSAB5-eAcUAG0oxgMI81iAK0lgAGtUNxS2UZ4AJirY+BA6BaIAXSIAM34wYCh2cBhJTk4+3V8+nKiAemeYKBBObZKfqPhMKD8eBgd7wfiYYgea63Jr3awEIA)上编写代码，专门有一项就叫做`DTS`

你会发现，我们写的代码都自动转换成了typescript类型声明。

当然，这在我们的VS Code编辑器中也能生成的。只需要在`tsconfig.json`文件中加上相关配置即可

```diff
{
  "compilerOptions": {
    "target": "es2016",                                  
    "esModuleInterop": true,                             
    "forceConsistentCasingInFileNames": true,            
    "strict": true,                                      
    "skipLibCheck": true,
    "outDir": "./dist",
+    "declaration": true,
+    "declarationDir": "./types",                                 
  },
  "include": ["src/**/*"],
  "exclude": ["./node_modules", "./dist", "./types"]
}
```

运行`tsc`，最后生成：**\[文件名].d.ts**

```typescript
declare const str = "hello";
type User = {
    id: number;
    name: string;
    show?: (id: number, name: string) => void;
};
declare const u: User;
declare const users: Array<User>;
declare function addUser(u: User): boolean;
```

也就是说，类型并不是真的全部消失了，而是被放到了专门的类型声明文件里。

`.d.ts`结尾的文件，就是类型声明文件。`d`的含义就是`declaration`

其实`typescript`本身就包含**两种文件类型**

1、`.ts`文件：既包含类型信息，又包含可执行代码，可以被编译成`.js`文件后执行，主要是我们编写文件代码的地方

2、`.d.ts`文件：只包含类型信息的类型声明文件，不会被编译成`.js`代码，仅仅提供类型信息，所以类型文件的用途就是提供类型信息

## 类型声明文件的来源

类型声明文件主要有以下三种来源。

*   TypeScript 编译器自动生成。
*   TypeScript 内置类型文件。
*   外部模块的类型声明文件，需要自己安装。

### 自动生成

只要使用编译选项`declaration`，编译器就会在编译时自动生成单独的类型声明文件。

下面是在`tsconfig.json`文件里面，打开这个选项。

```typescript
{
  "compilerOptions": {
    "declaration": true
  }
}
```

[declaration](https://www.typescriptlang.org/tsconfig#declaration)这个属性还有其他两个属性有强关联：

*   [`declarationDir`](https://www.typescriptlang.org/tsconfig#declarationDir)：指定生成的声明文件`d.ts`的输出目录

*   [`emitDeclarationOnly`](https://www.typescriptlang.org/tsconfig#emitDeclarationOnly)：只输出 `d.ts` 文件，不输出 JavaScript 文件

*   [`declarationMap`](https://www.typescriptlang.org/tsconfig#declarationMap)：为 `d.ts` 文件创建源映射

### 内置声明文件

安装 TypeScript 语言时，会同时安装一些内置的类型声明文件，主要是内置的全局对象（JavaScript 语言接口和运行环境 API）的类型声明。这也就是为什么`string`，`number`等等基础类型，Javascript的api直接就有类型提示的原因

内置声明文件位于 TypeScript 语言安装目录的`lib`文件夹内

![image-20240102214329416](./assets/image-20240102214329416.png)

这些内置声明文件的文件名统一为**lib.\[description].d.ts**的形式，其中`description`部分描述了文件内容。比如，`lib.dom.d.ts`这个文件就描述了 DOM 结构的类型。

如果想了解对应的全局对象类型接口，可以去查看这些内置声明文件。

`tsconfig.json`中的配置`target`和`lib`其实就和内置声明文件是有关系的。TypeScript 编译器会自动根据编译目标`target`的值，加载对应的内置声明文件，默认不需要特别的配置。我们也可以指定加载哪些内置声明文件，自定义配置`lib`属性即可:

```typescript
"lib":["es2020","dom","dom.iterable"]
```

> **为什么我们没有安装typescript之前也有提示？**
>
> 这是由于我们的`VS Code`等IDE工具在安装或者更新的时候，已经内置了typescript的lib。一般在`你的VS Code安装路径` -> `resources` -> `app` -> `extensios` -> `node_modules` -> `typescript` 下
>
> 如果你的`VS Code`一直没有升级，就有可能导致本地`VS Code`的`typescript`版本跟不上的情况，如果你的项目目录下，也安装的的有typescript，我们是可以进行切换的。
>
> 在`VS Code`中使用快捷键`ctrl(command) + shift + P`，输入`TypeScript`
>
> ![image-20240102215331260](./assets/image-20240102215331260.png)
>
> 选择`Select Typescript Version...`
>
> ![image-20240102215516047](./assets/image-20240102215516047.png)
>
> 你可以选择使用`VS Code`版本还是项目工作区的版本

### 外部类型声明文件

如果项目中使用了外部的某个第三方库，那么就需要这个库的类型声明文件。这时又分成三种情况了。

**1、第三方库自带了类型声明文件**

**2、社区制作的类型声明文件**

**3、没有类型声明文件**

没有类型声明这个很容易理解，我们现在不纠结这种情况，而且大多数情况下，我们也不应该去纠结他，关键是1,2两点是什么意思？其实我们下载两个常用的第三方库就能很明显的看出问题。

```shell
npm i axios lodash
```

> 注意：引入模块之前，涉及到模块的查找方式，因此在tsconfig.json中需要配置\*\*[module](https://www.typescriptlang.org/tsconfig#module)\*\*
>
> 对于现代 **Node.js 项目**，我们可以配置`nodenext`，注意这个配置会影响下面三个配置：
>
> ```typescript
> "moduleResolution": "nodenext",
> "esModuleInterop": true,
> "target": "esnext",
> ```
>
> 当然，**具体模块化的配置，不同的环境要求是不一样的，有一定的区别**，比如是nodejs环境，还是webpack的打包环境，或者说是在写一个第三方库的环境，对于模块化的要求是不一样的。而且还涉及到模块化解析方式等问题。这里就先不详细深入讲解了
>
> 我们先简单配置为`nodenext`即可

引入相关模块：

![image-20240103104705896](./assets/image-20240103104705896.png)

其实打开这两个库的源代码就能发现问题，axios是有`.d.ts`文件的，而lodash没有，也就是说根本没有类型声明，那当然就和提示的错误一样，无法找到模块的声明文件。

第三方库如果没有提供类型声明文件，社区往往会提供。TypeScript 社区主要使用 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)，各种类型声明文件都会提交到那里，已经包含了几千个第三方库。上面代码提示的错误，其实就是让我们到`@types`名称空间去下载lodash对应的类型声明，如果存在的话。当然，你也可以到[npm](https://www.npmjs.com/\~types)上进行搜索。几乎你知道的所有较大的库，都会在上面找到，所以一般来说也要下载或者搜索都比较简单，`@types`开头，`/`后面加上**第三方库原来的名字**即可，比如：

`@types/lodash`，`@types/jquery`，`@types/node`，`@types/react`，`@types/react-dom`等等

```typescript
npm i --save-dev @types/lodash
```

```typescript
import lodash from 'lodash'

const result = lodash.add(1, 2);
console.log(result)
```

![image-20240103120656959](./assets/image-20240103120656959.png)

默认情况下，typescript会从`node_modules/@types`文件夹下导入所有类型声明至全局空间，（需要注意只会导入script文件中的声明至全局空间，module文件对全局空间是隐藏的）。

可以通过[typeRoots](https://www.typescriptlang.org/tsconfig#typeRoots)选项设置一系列为文件路径，指示typescript从哪些地方导入类型信息，默认值为`node_modules/@types`。不用纠结，一般人不会去改动这个配置，只不过如果你希望往里面添加新的配置路径，别忘记把默认的`node_modules/@types`加上。

其实，nodejs本身也没有TypeScript的类型声明，因此你会发现在`.ts`文件中直接引入nodejs相关的模块同样会报错

```typescript
import path from "path"; // error 找不到模块"path"或其相应的类型声明
```

同样，我们直接在[DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)下载即可

```typescript
npm i @types/node -D
```

## 类型声明文件的用途

我们自己当然也能编写类型声明文件，但是声明文件`.d.ts`大多数时候是第三方库一起使用的，我们写代码教学阶段在nodejs环境下，单独去声明`.d.ts`文件没有太大的意义，首先大家要知道这个问题。所以，要使用`.d.ts`声明文件的场景一般是：

1、自己写了一个主要是Javascript代码的第三方库，需要给这写Javascript代码加上类型声明，以便用户使用的时候可以得到类型声明，方便调用API。

2、自己下载了别人写的第三方库，但是没有typescript类型声明，在社区 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)中也没有找到对应的类型声明，但是我们一定要用这个库，可以手动为这个库添加一些简单的类型声明，以免我们自己项目在使用这个第三方库没有类型声明报出错误提示。

3、在做应用项目的时候，需要补充一些全局的类型声明的时候，我们可能需要自己动手写`.d.ts`文件，其实这种情况大多数还是和第2点有关系

所以大家首先要明白类型声明文件使用的场景，我们再来说怎么去使用它。

## 编写类型声明文件

从之前`tsc`编译自动生成的`.d.ts`文件就能看出，大多使用`declare`关键字进行声明。

`declare`关键字用于告诉TypeScript编译器：某个变量、常量、函数或类已经存在，即使它在当前文件中没有定义。这是一种类型声明的方式，允许你在不提供具体实现的情况下，定义一个变量的类型。

它只是通知编译器某个类型是存在的，不用给出具体实现。而且，最重要的，**`declare`关键字修饰的只要不在模块文件中都是全局声明**，也就是在文件`.d.ts`文件中声明之后，后续就直接可用了，不用再进行导入等这些操作

> **注意：只要声明文件中出现顶层的 `import` 或 `export`，那么这个声明文件就会被当做模块**，模块中所有的声明都是局部变量或局部类型，必须 `export` 导出后，才能在其他文件中 `import` 导入使用。

`declare` 关键字可以描述以下类型。

*   变量（const、let、var 命令声明）
*   type 或者 interface 命令声明的类型
*   class
*   enum
*   函数（function）
*   模块（module）
*   命名空间（namespace）

**注意1：TS编译器会处理 tsconfig.json 的 [file](https://www.typescriptlang.org/tsconfig#files)、[include](https://www.typescriptlang.org/tsconfig#include)、[exclude](https://www.typescriptlang.org/tsconfig#exclude)对应目录下的所有 `.d.ts` 文件**

**注意2：如果`.d.ts`类型声明文件和可执行的`.ts`文件在同一目录下，文件名不能同名**

```typescript
//types.d.ts
declare var num: number;
declare let str1: string;
declare const str2 = "hello";

declare function power(a: number, b: number): number

type FnAdd = (a: number, b: number) => number

interface User  { 
  id: number
  name: string
}

declare module "foo" { 
  export var bar: number;
  export function baz(a: number): string;
}
```

**具体调用：**

```typescript
import { bar, baz } from "foo";

console.log(num);
console.log(str1);
console.log(str2);
const p = power(1, 2);

console.log(bar);
baz(10);

// 上面的代码在TS中并不会报错，因为在类型声明文件中已经声明了
// 但是并不能执行，因为运行时少了具体的实现
// 其实应该还有一个具体实现js文件，比如第三方引入的power函数的具体实现

const add: FnAdd = (a, b) => a + b;

const uu: User = {
  id: 1,
  name: "张三"
}
```

### declare module

`declare module`，应该算类型声明中的语法，它的作用其实在一般的工作场景中我们都是用来对模块声明进行增强的。

如果还不知道上面说的这段是什么意思，我们可以使用第三方库来模拟一下，比如我们导入了lodash库，但是他没有类型声明，我们之前已经通过`@types/lodash`导入了类型声明，如果没有这个类型声明的话，我们完全也能自己去声明`.d.ts`文件，简单的屏蔽模块导入错误即可

```typescript
//lodash.d.ts
declare module "lodash" { 
  export function add(a: number, b: number): number;
  export function ceil(n: number, precision?: number): number;
}
```

还比如我们在实际工作中经常可能遇到找不到图片模块的问题:

```typescript
import notFound from "./assert/404.png";

找不到模块“./assert/404.png”或其相应的类型声明。ts(2307)
```

这时，我们就可以在声明文件中处理这种模块的声明

```typescript
declare module "*.png" {
  const src: string;
  export default src;
}
```

其他后缀名的图片，甚至是css，你想以模块化的方式引入都可以用这个方式。

不过需要注意的是，这种方式用到了通配符`*`，所以仅仅相当于告诉了ts，遇到了这种后缀的模块化引入就别报错了，但是并不会去验证路径到底是否正确。

### declare namespace

`namespace` 是 ts 早期时为了解决模块化而创造的关键字，中文称为命名空间。

由于历史遗留原因，在早期还没有 ES6 的时候，ts 提供了一种模块化方案，使用 `module` 关键字表示内部模块。但由于后来 ES6 也使用了 `module` 关键字，ts 为了兼容 ES6，使用 `namespace` 替代了自己的 `module`，更名为命名空间。

随着 ES6 的广泛应用， `namespace`其实失去了原本的功能，有一些公司或者项目，可能会使用namespace拿来作为命名的区分。

比如，我们平时在业务系统中，一个比较常用的用法就是用**namespace**作为命名划分以免出现同名的情况，特别是在封装**api**类型的时候

```typescript
export namespace User {
  export interface Address { 
    province: string,
    city: string
  }
  export interface UserInfo { 
    _id: string;
    address: Address;
    age: number;
    loginId: string;
    loginPwd: string;
    loves: string[];
    name: string;
  }
}
```

### declare global

如果我们希望定义全局类型，那么就必须放在非模块文件中，简单来说就是文件首位不能出现`import`或者`export`，当然，如果当前文件已经是一个模块，但是希望导出一个全局类型，那么可以使用全局声明模块`declare global`，也就是说一般语法像下面这个样子：

```typescript
// global.d.ts
export {}

declare global{
  interface User { 
    id: number
    name: string
  }
}

// 使用:index.ts
let u: User = {
  id: 1,
  name: "typescript"
};
```

其实这样声明和之前在文件中直接写interface是一个意思，但是，约定俗称的，这样去声明全局模块看起来更加的规范明确，而且也没有必须要在非模块化文件中的这样的硬性要求。

所以，如果我们希望定义一些全局类型，更加推荐的是写在`declare global`中，特别是对原生代码类型的扩展。

比如我们要给全局类型String的原型上添加类型，就可以使用`declare global`去进行扩展

```typescript
// global.d.ts
export {};

declare global {
  interface String {
    prependHello(): string;
  }
}
```

`interface String`在是`lib.es5.d.ts`中有声明

使用：

```typescript
if (!String.prototype.prependHello) { 
  String.prototype.prependHello = function () {
    return "Hello, " + this;
  };
}

console.log("typescript".prependHello());
```

比如，我们还可以扩展原生的Array中的方法

```typescript
// global.d.ts
export {};

declare global {
  interface String {
    prependHello(): string;
  }

  interface Array<T> {
    removeLast(): T[];
  } 
}
```

使用：

```typescript
// index.ts
if (!String.prototype.prependHello) { 
  String.prototype.prependHello = function () {
    return "Hello, " + this;
  };
}

console.log("typescript".prependHello());

if (!Array.prototype.removeLast) {
  Array.prototype.removeLast = function () {
    this.pop();
    return this;
  };
}

const arr = ['a', 'b', 'c'];

console.log(arr.removeLast());
```

正如前面所说，大家需要留意，**如果类型声明文件中出现了`import`或者`export`等关键字，那么就会认为这个文件是一个模块声明，那么文件中所有使用declare声明的类型就自动变为了局部声明**

```typescript
export {}
```

## 声明合并

我们知道接口是可以声明合并的，但其实声明合并其实是TS中一个比较重要的特性，因此并不是接口所独有的。当然，我们一般用的较多的也就仅仅是接口的声明合并。其他的声明合并其实用的很少，滥用反而会引起混乱。这里列举了表格，表明哪些是可以声明合并的。

|      | 值 | 类 | 枚举 | 函数 | 类型别名 | 接口 | 命名空间 | 模块 |
| ---- | - | - | -- | -- | ---- | -- | ---- | -- |
| 值    | 否 | 否 | 否  | 否  | 是    | 是  | 否    | -  |
| 类    | - | 否 | 否  | 否  | 否    | 是  | 是    | -  |
| 枚举   | - | - | 是  | 否  | 否    | 否  | 是    | -  |
| 函数   | - | - | -  | 否  | 是    | 是  | 是    | -  |
| 类型别名 | - | - | -  | -  | 否    | 否  | 是    | -  |
| 接口   | - | - | -  | -  | -    | 是  | 是    | -  |
| 命名空间 | - | - | -  | -  | -    | -  | 是    | -  |
| 模块   | - | - | -  | -  | -    | -  | 是    | 是  |

## 三斜线指令

当我们在编写一个全局声明文件但又依赖其他声明文件时，文件内不能出现 `import` 去导入其他声明文件的声明，此时就可以通过三斜线指令来引用其他的声明文件。

三斜线指令本质上就是一个自闭合的 XML 标签，其语法大致如下：

```typescript
/// <reference path="./xxx.d.ts" />
/// <reference types="node" />
/// <reference lib="es2017.string" />
```

可以看出来，三斜线其实也是一种注释语句，只不过在原有注释两条斜线 `//` 的基础上多写一条变成了三斜线 `///` , 之后通过 `<reference />` 来引用另一个声明文件。TS 解析代码时看到这样的注释就知道我们是要引用其他声明文件了。

三个参数，代表三种不同的指令引用。

*   path
*   types
*   lib

**它们的区别是：`path` 用于声明对另一个文件的依赖，`types` 用于声明对另一个库的依赖，而`lib`用于声明对内置库的依赖**

> 全局声明文件不是全局都能用吗？为什么还需要引用？
>
> 注意我们前面说明`.d.ts`文件的**注意事项**，**TS编译器会处理 tsconfig.json 的 file、include、exclude对应目录下的所有 `.d.ts` 文件**
>
> 也就是说，如果在自己的项目中，出现了tsconfig.json声明之外的`.d.ts`文件是引用不了的。
>
> 另外，还有可能是我们需要引用其他第三方库的`.d.ts`文件
>
> 还有一种可能就是在第三方库或者特别是`DefinitelyTyped`中，`.d.ts`文件中的内容过多，为了更明显的区分不同的内容，会将文件中的内容拆分，然后再使用三斜线指令进行引用即可

**我们可以模拟一下这个场景：**

在`tsconfig.json`文件中，配置的`"include": ["src/**/*"]`。如果新建一个`.d.ts`文件在另外的目录，就解析不了这个文件。比如我们在根目录下创建新的目录`lib/index.d.ts`

```typescript
interface Student { 
  id: number
  name: string
}

type Level = "plain" | "silver" | "gold" | "platinum" | "diamond"
```

然后在`src/types.d.ts`中要使用`Student`和`Level`类型，现在这样是发现不了这两个类型的。

```typescript
/// <reference path="../lib/index.d.ts" />

interface User {
  id: number;
  name: string;
  level?: Level;
}
type showStudent = (stu: Student) => void;
```

使用三斜线指令之后，顺利找到类型。

> **注意：三斜线指令只能用在文件的头部**，如果用在其他地方，会被当作普通的注释。另外，若一个文件中使用了三斜线命令，那么在**三斜线指令之前只允许使用单行注释、多行注释和其他三斜线命令**，否则三斜杠命令也会被当作普通的注释。

我们也可以引入一下其他第三方库的`.d.ts`文件，比如我们可以引入vite，看看vite中的声明文件

```typescript
npm i vite
```

> **注意：** `vite`版本已经更新到5.0+了，需要nodejs版本18以上，如果nodejs版本跟不上，可以引入vite4.0+，
>
> ```typescript
> npm i vite@4
> ```

我们可以在自己的类型声明文件中，使用三斜线指令，引入一下vite中的类型

```typescript
/// <reference types="vite/client" />

type A = CSSModuleClasses
type B = ImportMeta["env"]
```

其实，`reference types` 也是有索引规则的，首先会在`node_modules`的`@types`下查找，没有的话，然后才到同名项目下查找，和nodejs的模块查找规则很类型，具体关于模块查找解析的内容这里就不展开了

## 相关TS代码

**randomNumber.ts**

```typescript
const randomNumber = (min: number, max: number): number => {
  let num = Math.floor(Math.random() * (min - max) + max);
  return num;
}
export default randomNumber;
```

**index.ts**

```typescript
import randomNumber from "./randomNumber.ts";
console.log(randomNumber(1, 100));
export default { randomNumber };
```

## webpack依赖与基本设置

```shell
npm i webpack webpack-cli -D
```

**webpack.config.js**

```typescript
const path = require('path')
/**
 * @type {import('webpack').Configuration}
 */
module.exports = {
  mode:"development",
  entry: path.resolve(__dirname, './src/index.ts'), // 入口文件
  output: {
    path: path.resolve(__dirname, './dist'), // 打包后的目录
    filename: '[name].[contenthash:6].js', // 打包后的文件
    clean: true, // 清理打包目录 /dist 文件夹
    publicPath: "/"
  },
  resolve: {
    // 引入文件时不需要加后缀。
    extensions: ['.ts', '.js', '.json'],
  }
}
```

## tsconfig.json基本配置

```typescript
{
  "compilerOptions": {
    "target": "es2016",                                 
    "module": "ESNext",
    "moduleResolution": "node",
    "noEmit": true,
    "allowImportingTsExtensions": true,                           
    "esModuleInterop": true,                             
    "forceConsistentCasingInFileNames": true,            
    "strict": true,                                      
    "skipLibCheck": true,             
  },
  "include": ["src/**/*.ts","src/**/*.d.ts"]
}
```

webpack运行命令：

```typescript
npx webpack -c webpack.config.js
```

当然也能直接配置到`script`脚本中

```typescript
"scripts": {
	"build": "webpack -c webpack.config.js"
},
```

## ts-loader安装

webpack本身并不能支持处理ts文件，因此需要`ts-loader`支持

```typescript
npm i typescript ts-loader -D
```

配置：

```typescript
const path = require('path')
/**
 * @type {import('webpack').Configuration}
 */
module.exports = {
  mode:"development",
  entry: path.resolve(__dirname, './src/index.ts'), // 入口文件
  output: {
    path: path.resolve(__dirname, './dist'), // 打包后的目录
    filename: '[name].[contenthash:6].js', // 打包后的文件
    clean: true, // 清理打包目录 /dist 文件夹
    publicPath: "/"
  },
  resolve: {
    // 引入文件时不需要加后缀。
    // 这里只配置vue,ts,js和json, 其他文件引入都要求带后缀，可以稍微提升构建速度
    extensions: ['.ts', '.js', '.json'],
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        exclude: /node_modules/,
        use: [
          {
            loader: 'ts-loader',
            options: {
              transpileOnly: true, // 关闭类型检查，即只进行转译，不进行类型检查 
            }
          }
        ],
      }
    ]
  }
}
```

## babel预设

```typescript
npm i babel-loader @babel/core @babel/preset-env -D
```

配置：

```typescript
const path = require('path')
/**
 * @type {import('webpack').Configuration}
 */
module.exports = {
  mode:"development",
  entry: path.resolve(__dirname, './src/index.ts'), // 入口文件
  output: {
    path: path.resolve(__dirname, './dist'), // 打包后的目录
    filename: '[name].[contenthash:6].js', // 打包后的文件
    clean: true, // 清理打包目录 /dist 文件夹
    publicPath: "/"
  },
  resolve: {
    // 引入文件时不需要加后缀。
    // 这里只配置vue,ts,js和json, 其他文件引入都要求带后缀，可以稍微提升构建速度
    extensions: ['.ts', '.js', '.json'],
  },
  module: {
    rules: [
      {
        test: /\.m?jsx?$/,
        exclude: /node_modules/,
        use: 'babel-loader'
      },
      {
        test: /\.tsx?$/,
        exclude: /node_modules/,
        use: [
          {
            loader: 'ts-loader',
            options: {
              transpileOnly: true, // 关闭类型检查，即只进行转译，不进行类型检查 
            }
          }
        ],
      }
    ]
  }
}
```

## babel的ts预设

```typescript
npm i @babel/preset-typescript -D
```

配置：

```typescript
const path = require('path')
/**
 * @type {import('webpack').Configuration}
 */
module.exports = {
  mode:"development",
  entry: path.resolve(__dirname, './src/index.ts'), // 入口文件
  output: {
    path: path.resolve(__dirname, './dist'), // 打包后的目录
    filename: '[name].[contenthash:6].js', // 打包后的文件
    clean: true, // 清理打包目录 /dist 文件夹
    publicPath: "/"
  },
  resolve: {
    // 引入文件时不需要加后缀。
    // 这里只配置vue,ts,js和json, 其他文件引入都要求带后缀，可以稍微提升构建速度
    extensions: ['.ts', '.js', '.json'],
  },
  module: {
    rules: [
      {
        test: /\.m?jsx?$/,
        exclude: /node_modules/,
        use: 'babel-loader'
      },
      {
        test: /\.tsx?$/,
        exclude: /node_modules/,
        use: [
          // {
          //   loader: 'ts-loader',
          //   options: {
          //     transpileOnly: true, // 关闭类型检查，即只进行转译，不进行类型检查 
          //   }
          // },
          {
            loader: 'babel-loader',
            options: {
              presets: [
                [
                  "@babel/preset-typescript",
                  {
                    allExtensions: true, 
                  },
                ],
              ]
            }
          }
        ],
      }
    ]
  }
}
```

