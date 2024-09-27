# Overview
After the first 4.5 seconds of being swallowed and settling down, any creature or player eaten by a predator will begin to be digested. The pred's digestion meter will slowly tick up with no way to backtrack it. If the digestion meter reaches full, their current prey will be digested with no way to stop the process.

# Calculation
Digestion occurs when the digestion progress value reaches 10,000. Every tick, the digestion progress increases by the pred's current digestion rate. This will always start with the pred's initial digestion rate and will increase each tick by their 