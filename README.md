# Lonfon
THIS HACK GIVES PREDICTION BASED ON AI
function predictNext(results) {
    // results = last 5 values like ["B", "S", "B", "B", "S"]

    let bigCount = results.filter(r => r === "B").length;
    let smallCount = results.filter(r => r === "S").length;

    // Rule 1: More Big → Next Big
    if (bigCount > smallCount) return "B";

    // Rule 2: More Small → Next Small
    if (smallCount > bigCount) return "S";

    // Rule 3: Equal → Follow last trend
    let last = results[results.length - 1];
    return last;
}

// Example usage:
let lastFive = ["S", "S", "B", "B", "B"]; // 5th → last
let prediction = predictNext(lastFive);

console.log("Next Prediction:", prediction);
