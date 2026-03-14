# Js-intro
My Java script introduction file
// Personal introduction

const name = "John OYe";
const age = 36;
const favoriteLanguage = "BD"; // Programming language

console.log("Name:", name);
console.log("Age:", age);
console.log("Favorite Programming Language:", favoriteLanguage);

// Optional: Add a friendly message
console.log(`\nHello! I'm ${name}, ${age} years old, and I love programming in ${favoriteLanguage}!`);

// Bonus: Show the current year and birth year calculation
const currentYear = new Date().getFullYear();
const birthYear = currentYear - age;
console.log(`\nBorn in: ${birthYear}`);

// Bonus: Display current date and time of running the script
const now = new Date();
console.log(`Script ran on: ${now.toLocaleDateString()} at ${now.toLocaleTimeString()}`);
