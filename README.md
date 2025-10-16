import React, { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  // Handlers
  const increment = () => setCount(count + 1);
  const decrement = () => setCount(count - 1);
  const reset = () => setCount(0);

  return (
    <div
      style={{
        display: "flex",
        flexDirection: "column",
        alignItems: "center",
        justifyContent: "center",
        height: "100vh",
        backgroundColor: "#f0f4f8",
        fontFamily: "sans-serif",
      }}
    >
      <h1 style={{ color: "#333" }}>Counter App</h1>
      <h2 style={{ fontSize: "2rem", margin: "20px 0" }}>{count}</h2>

      <div>
        <button
          onClick={increment}
          style={{
            backgroundColor: "#4CAF50",
            color: "white",
            border: "none",
            padding: "10px 20px",
            margin: "5px",
            borderRadius: "8px",
            cursor: "pointer",
            fontSize: "1rem",
          }}
        >
          Increment
        </button>

        <button
          onClick={decrement}
          style={{
            backgroundColor: "#f44336",
            color: "white",
            border: "none",
            padding: "10px 20px",
            margin: "5px",
            borderRadius: "8px",
            cursor: "pointer",
            fontSize: "1rem",
          }}
        >
          Decrement
        </button>

        <button
          onClick={reset}
          style={{
            backgroundColor: "#2196F3",
            color: "white",
            border: "none",
            padding: "10px 20px",
            margin: "5px",
            borderRadius: "8px",
            cursor: "pointer",
            fontSize: "1rem",
          }}
        >
          Reset
        </button>
      </div>
    </div>
  );
}
