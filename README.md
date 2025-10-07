# Experiment 6: Simple Two-Stage Queue Simulation 

**QUESTION:**

Write a Python program to simulate a two-stage queue system (like hospital 
registration and consultation). Each customer first goes through Stage 1, then moves to Stage 2. 
Assume arrival order is fixed, and service times at both stages are random.

**AIM:**

To understand how customers move through a two-stage queue system and observe waiting 
times in a simple simulation.

**Software required:** Visual Components and Python

**Algorithm:**

<img width="516" height="259" alt="{8B8CA9FF-622C-4061-8B79-51F6DC5D3C7E}" src="https://github.com/user-attachments/assets/59dbf29d-7cd6-42d6-807d-915ea04d4352" />

**Mathematical Expression:**

<img width="794" height="220" alt="{BE6C888B-9D88-4781-BC6B-711A6F22BD27}" src="https://github.com/user-attachments/assets/92d50932-02a0-43b0-8e12-ac95b4a18b43" />

**PROGRAM:**
```
import random 
# Input 
n = int(input("Enter number of customers: ")) 
time_stage1 = 0   # when Stage 1 is free 
time_stage2 = 0   # when Stage 2 is free 
print("\n--- Two Stage Queue Simulation ---") 
print("Cust | Stage1 Finish | Stage2 Finish") 
for i in range(1, n+1): 
    # Random service times between 1 and 5 units 
    s1 = random.randint(1, 5) 
    s2 = random.randint(1, 5) 
    # Stage 1 
    time_stage1 += s1 
    finish1 = time_stage1   
    # Stage 2 (starts when both stage2 is free and stage1 is done) 
    time_stage2 = max(time_stage2, finish1) + s2 
    finish2 = time_stage2    
    print(f"{i:4} | {finish1:13} | {finish2:12}") 
```
**OUTPUT:**

<img width="385" height="252" alt="{2D114418-9236-4700-A089-09AC0244E490}" src="https://github.com/user-attachments/assets/c722943c-543d-4b52-b41a-bdab3ae2432f" />

**RESULT:**
The program successfully simulates a two-stage queue in a simple way.

