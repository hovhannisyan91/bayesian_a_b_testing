# In-Class Group Assignment  

## Designing a Bayesian A/B Test with Thompson Sampling

- **Duration:** 25–30 minutes  
- **Group Size:** 4–5 students  

## Scenario

Your startup is testing **4 checkout page designs**:

- Control (A)
- Design B
- Design C
- Design D

**Goal:** Increase conversion rate.

**Traffic:** 40,000 visitors per week.

This time, instead of sending the same amount of traffic to each version, the company wants to use **Thompson Sampling**.

That means:

- At the beginning, all versions get a chance
- Over time, better-performing versions get more traffic
- The system keeps learning as new users arrive

You are the analytics team. Your task is to design the **experiment flow**, the **system architecture**, and the **decision rules**.

You do **not** need to calculate Bayesian formulas by hand.  
You only need to design the system.


## Deliverables

Each group must produce:

1. A flowchart of the experiment process  
2. A system architecture diagram  
3. A clear decision policy  


## Part 1 | Experiment Flowchart

Draw a flowchart that includes at least these steps:

- User visits the website
- System assigns a version using Thompson Sampling
- User sees version A, B, C, or D
- Exposure is logged
- Conversion or no conversion is tracked
- Results are stored
- Model updates beliefs about each version
- Traffic is adjusted
- Decision is made: continue, stop, or deploy winner

Your flowchart should clearly show how the system learns over time.


## Part 2 | System Architecture

Design the main components needed to run this experiment.

Include the following:

### 1. Assignment Layer
- How is the user assigned to a variant?
- How do you make sure the same user always sees the same version?

### 2. Data Layer
Define the main tables:

- **Exposure table**  
  - `user_id`
  - `variant`
  - `timestamp`

- **Conversion table**  
  - `user_id`
  - `converted`
  - `timestamp`

- **Experiment table**  
  - `experiment_id`
  - `status`
  - `start_date`
  - `metric`

- **Posterior state table**  
  - `variant`
  - `alpha`
  - `beta`

### 3. Analytics Layer
Include:

- Posterior update module
- Thompson Sampling module
- Monitoring dashboard

### 4. Decision Layer
Explain:

- When do you check results?
- When do you stop the test?
- Who approves the final winner?


## Part 3 | Thompson Sampling Logic

Answer these questions:

### 1. How does Thompson Sampling work in simple words?
Explain how the system decides which version gets the next user.

### 2. Why is it useful?
Explain why this method can be better than splitting traffic equally all the time.

### 3. What data updates the model?
What happens after a user converts or does not convert?


## Part 4 | Decision Rule

After running the experiment, you observe this:

| Variant | Conversion Rate |
|---------|-----------------|
| A       | 10.0%           |
| B       | 11.5%           |
| C       | 10.8%           |
| D       | 12.1%           |

Because the test is adaptive, the traffic was **not equally split**.

Define your rule for:

- Declaring a winner
- Continuing the test
- Stopping weak variants
- Deploying the final version

You may use simple rules such as:

- Stop when one version has a very high probability of being the best
- Continue if uncertainty is still high
- Do not stop too early if sample sizes are too small


## Part 5 | Final Recommendation

Write a short final policy for the company:

- What should happen if D looks best?
- Should the team deploy it immediately?
- Should they wait for more data?
- Should weak variants be removed?


## Evaluation Criteria (10 Points)

| Component | Points |
|----------|--------|
| Clear flowchart | 2 |
| Good architecture design | 2 |
| Proper data tables | 2 |
| Correct Thompson Sampling idea | 2 |
| Clear decision rule | 2 |
