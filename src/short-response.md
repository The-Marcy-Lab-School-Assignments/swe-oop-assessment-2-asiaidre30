# Section 2 — Short Response

Write your responses directly in this file. Follow markdown formatting guidelines. Check the rubric.md file to see how your short responses will be graded. 

As a quick guide, check the following before submitting:
- [] Answered all parts of every question
- [] No typos or grammar mistakes (use grammarly!)
- [] Accurately uses relevant technical terminology
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Responses are concise and easy to comprehend

---

## Question 1

In your own words, explain what does _encapsulation_ refer to? Why is this concept beneficial when programming? 

Provide a code snippet to illustrate _encapsulation_.

## Response 2
 ### Encapsulation 
 
*Encapsulation* means keeping an object’s data private and only allowing access through methods. This is helpful because it protects the data, `stops other code from changing things by accident`, and keeps the program organized. Encapsulation is beneficial because it protects the data inside a class and stops other parts of the program from accidentally breaking it. 

``` 
class Student {
  private int grade;

  public int getGrade() {
    return grade;
  }

  public void setGrade(int g) {
    grade = g;
  }
} 
```
This code shows `encapsulation` because the variable grade is private, so no one outside the class can touch it directly. The only way to read or change the grade is through the public methods getGrade() and setGrade(). This keeps the data safe and lets the class control how its own info is used.



## Question 2

Explain what the `this` keyword is. Why is the `this` keyword useful?

In the code snippet below, what does `this` refer to?

```js
class Counter {
	constructor() {
		this.count = 0;
	}
  increment() {
    this.count++;
  }
}

const counterA = new Counter();
const counterB = new Counter();

counterA.increment();
counterA.increment();
counterA.increment();

counterB.increment();

console.log(counterA.count);
console.log(counterB.count);
```

## Response 2

### `this` Keyword

The 'this' keyword is a way for an object to refer to itself within its own class. When you use this, you are pointing to the object that is currently running the code. `It helps the program know exactly which object’s data you want to use or change. ' This is useful because it keeps things clear when you have many objects from the same class. Each object has its own data, and this code makes sure it works with the correct object. It also helps avoid confusion if a method has a parameter name that is the same as a variable inside the class; overall, it makes your code easier to understand and prevents mistakes.

​In this code, this refers to the exact Counter object that is calling the method. If `counterA.increment()` is running, then this means counterA, and it changes counterA’s count. If `counterB.increment()` is running, then this means counterB is changing its count. Each object uses this to update its own value.




## Question 3

In your own words, explain what **polymorphism** means in OOP. Provide an example in code that demonstrates polymorphism.

## Response 3
### Polymorphism 



`Polymorphism` means **different classes can have methods with the same name, but each class can perform that method in its own way**. It lets one method call behave differently depending on the object that is using it. `Polymorphism` is useful because it makes code flexible, because you can write one method call, and each object will automatically use its own version of the method. This helps keep the code simpler and easier to update.

```
class Animal {
  void sound() {}
}
class Dog extends Animal {
  void sound() {
     console.log('bark');
 }

class Cat extends Animal {
  void sound() {
    console.log('Meow');
  }
 }
};
```

This code shows polymorphism because Dog and Cat both have the **same method name (sound()), but each one does something different**. When the method is called on a Dog object, it prints `Bark`. When it’s called on a Cat object, it prints `Meow.` The method changes based on the object type, even though the method name is the same . That's exactly what polymorphism is.





## Question 4

You're building a game where players can raise different digital pets: Cats, Dogs, and Birds. All pets have have a `name`, `energy` level, and `happiness` level and can all `sleep`. Cats have the ability to `hunt`, dogs have the ability to `chase`, and birds have the ability to `fly`.

**Part A:** Describe in words how you would use inheritance to organize these classes.

**Part B:** Explain one advantage of using inheritance here instead of creating three completely separate classes.

## Response 4
### How I would use inheritance




I would create a main parent class called Pet.This parent class would hold all the shared traits that every pet has, like

* Name 
* Energy 
* Happiness
* asleep () method 


Then, **I would make three child classes**: `Cat, Dog, and Bird`. Each one would extend the Pet class, meaning they would automatically get all the shared features from the parent. After that, each child class would only add its special ability, like:

* Cat = hunt()
* Dogs = chase()
* Birds = fly 

This keeps all the common code in one place while still giving each animal its own unique behavior. 

​

#### Advantages of using inheritance

Using inheritance makes the code cleaner and easier to manage. Instead of writing the same code three times for each pet, we write all shared features only once in the parent class.

​
This:

* Saves time.
* Reduces repeated code.
* Makes updates easier.
* Keeps your project organized.