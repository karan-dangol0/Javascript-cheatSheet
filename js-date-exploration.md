# 📅 JavaScript Date Exploration

This markdown documents a sample JavaScript snippet that explores different `Date` object methods and outputs.

```js
let now = new Date();
let fromMilliseconds = new Date(2432432423433);
let stringDate = new Date("2025-3-12"); // Note: Month is 1-indexed in string
let componentDate = new Date(2025, 0, 1, 25, 50, 50);
// Month is 0-indexed here, and 25h rolls over to next day

console.log("===== Date Creation =====");
console.log("Now:", now);
console.log("From Milliseconds:", fromMilliseconds);
console.log("From String ('2025-3-12'):", stringDate);
console.log("From Components (2025,0,1,25,50,50):", componentDate);

console.log("\n===== Local Getters =====");
console.log("Year:", now.getFullYear());
console.log("Month (0=Jan):", now.getMonth());
console.log("Date (Day of Month):", now.getDate());
console.log("Day (0=Sunday):", now.getDay());
console.log("Hours:", now.getHours());
console.log("Minutes:", now.getMinutes());
console.log("Seconds:", now.getSeconds());
console.log("Milliseconds:", now.getMilliseconds());

console.log("\n===== Time Info =====");
console.log("Timestamp (ms since 1970):", now.getTime());
console.log("Timezone Offset (min):", now.getTimezoneOffset());

console.log("\n===== UTC Getters =====");
console.log("UTC Year:", now.getUTCFullYear());
console.log("UTC Month:", now.getUTCMonth());
console.log("UTC Date:", now.getUTCDate());
console.log("UTC Day:", now.getUTCDay());
console.log("UTC Hours:", now.getUTCHours());
console.log("UTC Minutes:", now.getUTCMinutes());
console.log("UTC Seconds:", now.getUTCSeconds());
console.log("UTC Milliseconds:", now.getUTCMilliseconds());

console.log("\n===== String Representations =====");
console.log("toString():", now.toString());
console.log("toDateString():", now.toDateString());
console.log("toTimeString():", now.toTimeString());
console.log("toUTCString():", now.toUTCString());
console.log("toISOString():", now.toISOString());

console.log("\n===== Locale-Specific =====");
console.log("toLocaleDateString():", now.toLocaleDateString());
console.log("toLocaleTimeString():", now.toLocaleTimeString());
console.log("toLocaleString():", now.toLocaleString());

console.log("\n===== Raw Values =====");
console.log("valueOf() (same as getTime):", now.valueOf());
console.log("toJSON():", now.toJSON());
```

This script demonstrates how to create dates from different inputs, retrieve date/time components, view UTC vs local values, and format the date object in various human-readable ways.
