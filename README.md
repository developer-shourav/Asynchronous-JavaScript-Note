
---

# 📘 Mastering Asynchronous JavaScript: Callbacks, Promises & Async/Await


---

## 🔹 How JavaScript Runs in the Browser

ব্রাউজারের ভিতরে একটি **JavaScript Runtime Environment** থাকে।

এই runtime environment এর ভিতরে থাকে একটি **JavaScript Engine** (যেমন: Chrome browser এ **V8 Engine**)।

JavaScript Engine এর কাজ হলো:

* JavaScript code কে **machine understandable code** এ রূপান্তর করা
* তারপর সেই code execute করা

---

## 🔹 JavaScript Nature

JavaScript স্বাভাবিকভাবে:

* ✅ **Single-threaded**
* ✅ **Synchronous**
* ✅ **Blocking (by default)**

এর মানে হলো JavaScript **এক সময় একটাই কাজ করতে পারে**।

একটা কাজ শেষ না হওয়া পর্যন্ত পরের কাজ শুরু হয় না।

---

## 🔹 Call Stack কী?

JavaScript এর সব **function execution** হয় একটি **Call Stack** এর মাধ্যমে।

Call Stack কে আমরা **বইয়ের স্তুপ** এর সাথে তুলনা করতে পারি।

ধরো:

* আমরা একটার উপর একটা বই রেখে একটা স্তুপ বানালাম
* সেখানে ৫–১০টা বই রাখা হলো

এখন যদি আমরা একটি বই নিতে চাই:

* তাহলে **সবার শেষে রাখা বইটাই সবার আগে নিতে হবে**

এই নিয়মটাকে বলা হয়:

> **LIFO (Last In First Out)**

JavaScript এর **function call stack ঠিক এই নিয়মেই কাজ করে**।

---

## 🔹 JavaScript Event Loop

JavaScript যদিও **single-threaded**, তবুও এটি **asynchronous task handle করতে পারে**।

এই কাজটি সম্ভব হয় **Event Loop** এর মাধ্যমে।

JavaScript Runtime Environment এর ভিতরে কয়েকটি গুরুত্বপূর্ণ অংশ থাকে:

```
Call Stack  ----->  Web APIs (To perform asynchronous task)
     ⬆                  |
     |                  ⬇
 Event Loop <---- Callback Queue (FIFO Method - First In First Out)
```

### Flow Explanation

1️⃣ JavaScript প্রথমে **Call Stack** এ code execute করে

2️⃣ যদি কোনো **asynchronous task** আসে (যেমন: `setTimeout`, `fetch`, `DOM events`)

তাহলে সেটা চলে যায় **Web APIs** এ

3️⃣ কাজ শেষ হলে সেই callback চলে যায় **Callback Queue** তে

4️⃣ **Event Loop check করে** Call Stack খালি আছে কিনা

5️⃣ Stack খালি থাকলে Queue থেকে callback এনে **Call Stack এ push করে**

---

## 🔹 Synchronous Code Example

```javascript
const processOrder = (customer) => {
  console.log("Process order for customer 1");

  var currentTime = new Date().getTime();
  while (currentTime + 3000 > new Date().getTime());

  console.log("Order Processed for customer 1");
};

console.log(`Take order for customer 1`);
processOrder();
console.log(`Complete order for customer 1`);
```

এখানে **JavaScript sequentially line by line execute করবে**।

---

## 🔹 Asynchronous Code Example

```javascript
const processOrder = (customer) => {
  console.log("Process order for customer 1");

  setTimeout(() => {
    console.log("3 seconds later log");
  }, 3000);

  console.log("Order Processed for customer 1");
};

console.log(`Take order for customer 1`);
processOrder();
console.log(`Complete order for customer 1`);
```

এখানে `setTimeout` asynchronous হওয়ায় JavaScript **wait না করে পরের code execute করে**।

---

## 🔹 Flow Control Problem / Execution Order Control

Asynchronous programming এ একটা সমস্যা হলো:

👉 **Execution order control করা**

এটা সমাধান করার জন্য JavaScript এ ৩টা পদ্ধতি আছে:

1️⃣ **Callback Functions**

2️⃣ **Promises**

3️⃣ **Async / Await**

---

## 🔹 Using Callback Functions

```javascript
const takeOrder = (customer, callback) => {
  console.log(`Take order for ${customer}`);
  callback(customer);
};

const processOrder = (customer, callback) => {
  console.log(`Process order for ${customer}`);

  setTimeout(() => {
    console.log(`Cooking Completed`);
    console.log(`Order Processed for ${customer}`);
    callback(customer);
  }, 3000);
};

const completeOrder = (customer) => {
  console.log(`Complete order for ${customer}`);
};

takeOrder("Shourav", (customer) => {
  processOrder(customer, (customer) => {
    completeOrder(customer);
  });
});
```

⚠️ সমস্যা:

Callback এর ভিতরে callback দিতে দিতে code **nested হয়ে যায়**।

এটাকে বলা হয়:

> **Callback Hell**

---

## 🔹 Using Promises (Recommended)

Promise এর মাধ্যমে asynchronous task handle করা অনেক সহজ।

```javascript
const hasMeeting = false;

const meeting = new Promise((resolve, reject) => {
  if (!hasMeeting) {
    const meetingDetails = {
      name: "Management Meeting",
      location: "Google Meet",
      time: "11:00 PM",
    };

    resolve(meetingDetails);
  } else {
    reject(new Error("Meeting already scheduled"));
  }
});
```

### Promise Chaining

```javascript
meeting
  .then(addToCalendar)
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.log(err.message);
  });
```

✔️ এখানে **একটা catch দিয়েই সব error handle করা যায়**।

---

### 🔹 Promise.all()

যখন আমরা একাধিক Promise একসাথে run করতে চাই।

```javascript
Promise.all([problem1, problem2]).then((res) => {
  console.log(res);
});
```

Result:

```
["Problem 1 solved", "Problem 2 solved"]
```

---

### 🔹 Promise.race()

যে Promise টা **আগে resolve হবে**, তার result পাওয়া যাবে।

```javascript
Promise.race([problem1, problem2]).then((res) => {
  console.log(res);
});
```
⚠️ সমস্যা:

Promise ও বেশি প্রগ্রাম্মের Friendly না, একটার পর একটা then করতে করে অনেক বড় একটা code block তৈরি  হয়ে যেতে পারে।  **Large Application এ then গুলো অনেক বড় হয়ে যায়। Flow বুঝা কঠিন হয়ে যায়**।


---

## 🔹 Async / Await (Most Recommended)

`async / await` ব্যবহার করলে Promise code **synchronous code এর মতো readable হয়ে যায়**।

```javascript
async function friendlyFunction() {
  return "Hello Friend";
}

console.log(friendlyFunction());
```

⚠️ Async function সবসময় **Promise return করে**।

---

## 🔹 Async / Await Example

```javascript
async function myMeeting() {
  const meetingDetails = await meeting;
  const calendar = await addToCalendar(meetingDetails);

  console.log(calendar);
}

myMeeting();
```

---

### 🔹 Error Handling with Try/Catch

```javascript
async function myMeeting() {
  try {
    const meetingDetails = await meeting;
    const calendar = await addToCalendar(meetingDetails);

    console.log(calendar);
  } catch {
    console.log("Something went wrong");
  }
}

myMeeting();

console.log("Hello World");
```

---

✅ **Summary**

JavaScript asynchronous programming handle করার ৩টি প্রধান উপায়:

1️⃣ **Callbacks** → পুরোনো পদ্ধতি (Callback Hell সমস্যা)

2️⃣ **Promises** → ভালো structured solution (অনেক বড় হয়ে গেলে বুঝতে সম্যা হয়।)

3️⃣ **Async / Await** → সবচেয়ে readable এবং modern approach

---

