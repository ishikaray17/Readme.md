import React, { useState } from "react";
import db from "./db.js";
import "./index.css";
import dietData from "./diet.js";
import AppDesign from "./appdesign.jsx"



function App() {
const data = {
    "Runny Nose/Iriitated throat":"Cold & Cough",
    "less bowel movement/Hard Stool":"Constipation",
    "Gastric Problem / Indigestion":"Acidity",
    "Low Energy / Vitamin Deficiency/dizzy feeling":"Weakness",
    "Vomiting / loose motion":"Food poisoning",
     "Stomach Infection / Bacterial Infection":"Food poisoning",
     "mouth redness/painful sores/swelling in mouth":"mouth ulcers",
     
  };
  const dietData = {
    "Cold & Cough": "kadha(4cloves+ginger+5black pepper+3cardamom+10tulsi leaves+cinnamon+1TBSjaggery),honey+gingerjuice+blackpepper,rub palm&feet&chest with warm mustard oil.",
    "Constipation": "drink isabgol(psyllium husk),eat fiber-rich food(chia seeds,oats,broccoli,figs,sweet potatoes),warm water+1tbs ghee before bed.",
    "Acidity": "chew raw (cumin+fennel seeds),drink warm lemon water,drink buttermilk,avoid spicy food.",
    "Weakness": "green leaves(spinach,corriander,moringa leaves),citrus fruits(orange,lemon),banana shake with dry fruits,eat eggs,fatty fish .",
    "Food poisoning": "ORS, coconut water, khichdi,soaked poha with sugar and banana,fermented foods(curd,uttapam,idli),soaked sabja seeds .",
    "mouth ulcers": "apply aloe vera gel, drink plenty of water, avoid spicy and acidic foods,apply ghee on infected areas.",
  };
const [symptom, setSymptom] = useState("");
  const [result, setResult] = useState(null);



  // Function
  const predictDisease = () => {
    if (symptom === "") {
      setResult({ disease: "", diet: "Please select a symptom" });
    } else {
      const disease = data[symptom];
      const diet = dietData[disease];

      setResult({
        disease: disease,
        diet: diet
      });
    }
  };

  return (
    <div style={{ textAlign: "center", marginTop: "50px" }}>
      <AppDesign />

      {/* Dropdown */}
      <select onChange={(e) => setSymptom(e.target.value)}>
        <option value="">Select Symptom</option>
        {Object.keys(data).map((key) => (
          <option key={key} value={key}>
            {key}
          </option>
        ))}
      </select>

      <br /><br />

      {/* Button */}
      <button onClick={predictDisease}>Get Result</button>

      <br /><br />

      {/* Output */}
      {result && (
        <div>
          <h2>Problem: {result.disease}</h2>
          <p><b>Diet:</b> {result.diet}</p>
        </div>
      )}
    </div>
  );
};

export default App;
