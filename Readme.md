# React Basics: Explanation and Examples

### 1. Props (Properties)
**Explanation:** Props are used to pass data from a parent component to a child component. They are read-only and help make components reusable.
**Example:**
```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}
// Usage: <Greeting name="Aashish" />


2.State and Use State Hook
Explanation: State component ki internal memory hoti hai jo badal sakti hai. useState ek hook hai jisse hum functional components mein state add karte hain. Jab state change hoti hai, React UI ko update kar deta hai.

import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0); // count: value, setCount: function to update

  return (
    <div>
      <p>Aapne {count} baar click kiya</p>
      <button onClick={() => setCount(count + 1)}>Click Me</button>
    </div>
  );
}
3. useEffect Hook
Explanation: Ye hook "side effects" ke liye use hota hai, jaise API se data lana ya timer chalana. Ye tab chalta hai jab component screen par render ho jata hai
import React, { useState, useEffect } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);

    return () => clearInterval(interval); // Cleanup: timer ko rokne ke liye
  }, []); // [] ka matlab ye sirf ek baar chalega jab component load hoga

  return <h2>Timer: {seconds} seconds</h2>;
}
