# Reinforcement-Learning-Guided Diffusion Model for van der Waals (vdW) Heterostructures
**Group Members: Angus, Fatiha, Hamza, Ian**

## Project Idea
We aim to develop a diffusion model integrated with reinforcement learning, with the primary objective of generating novel van der Waals (vdW) heterostructures.

vdW heterostructures are engineered materials formed by stacking two or more distinct two-dimensional (2D) materials, such as graphene and hexagonal boron nitride, held together by relatively weak vdW interactions rather than conventional chemical bonds. These heterostructures offer considerable flexibility in tailoring material properties, making them particularly promising for semiconductor applications. However, current discovery methods rely predominantly on screening-based approaches. Existing 2D materials are selected and combined, often guided by physical heuristics and computational screening, before promising heterostructures undergo further evaluation, typically through experimental characterisation. Although effective, this approach is largely constrained to known material constituents and can become computationally expensive as the design space of possible combinations and stacking configurations expands.

Our proposed hackathon project aims to address these limitations through a generative, inverse-design approach. By integrating diffusion models with reinforcement learning, we seek to explore and generate previously unexplored vdW heterostructures, guided by target properties relevant to semiconductor applications.

## Team Composition and Task Split
**General Workflow:**
1. Data Preparation
2. Diffusion Model Development
3. Surrogate Model for Property Predictions
4. Reinforcement Learning Integration

**Data Preparation:**
- Identify relevant datasets (e.g. vdW bilayers database, JARVIS-DFT 2D, etc.)
- Extract material properties (e.g. band gaps, lattice parameters, interlayer distance, band alignment, etc.)
- Define any valid material combinations and structural constraints
- Build a training dataset and train/validation/test splits

**Diffusion Model Development:**
- Research suitable generative diffusion model architectures (try a low-dimensional one)
- Design a good representation of vdW heterostructures
- Implement and train a diffusion model
- Generate novel heterostructures
- Baseline benchmarking: validity, uniqueness and novelty, diversity and property distribution match against the data

**Surrogate Model for Property Predictions:**
- Train a surrogate model to do property predictions
- Evaluate on held-out data

Note: Density functional theory calculations would take too long to work, so we need to do some sort of surrogate modelling to quantify the outputs from the reinforcement-learning-guided diffusion model. We don’t need to apply this surrogate model for the diffusion model as it outputs a distribution of structures it has been trained on, but the RL-guided model will not be.  

**Reinforcement Learning Integration:**
- Define a reward function for generated heterostructures
- Choose target properties
- Implement a reinforcement learning algorithm to guide the diffusion model 
- Optimise generated structures towards target properties
- RL Benchmarking: Compare RL-guided generation against an unguided baseline

Tasks will be split accordingly on the day of the hackathon.

## Grant Support
Claude Team Monthly Plan (Premium seat): £113 per head per month × 4 members = **£452**

