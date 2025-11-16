# The-Asynchronous-Shopper.c
The Asynchronous Shopper: Imagine you are building an online shopping application. Write an asynchronous function called placeOrder that simulates placing an order and returns a promise. The promise should resolve with an order confirmation message after a random delay.

async function confirmation() {
    await new Promise(resolve => {
      setTimeout(() => {
        console.log("ur order has been placed.");
        resolve();
      }, 5000);
    });
  }

confirmation();
