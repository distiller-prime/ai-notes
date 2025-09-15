# AI Glossary

A living, practitioner-focused glossary spanning core and adjacent AI/ML domains. Terms are grouped by domain for faster contextual recall. Each definition aims to be: concise, disambiguating, and implementation-aware. Cross-domain overlaps are called out explicitly.

## Legend

- (aka) alternate naming variant
- (⇄) closely related / contrast term
- (★) especially operationally important
- Sections alphabetize terms within their scope

---

## 1. General Machine Learning

- Bias (statistical): Systematic error causing model predictions to deviate from true relationships.
- Concept Drift: Change in the statistical relationship between features and target over time.
- Data Leakage: Inadvertent inclusion of future or target-derived information in training data leading to inflated performance.
- Ensemble: Combination of multiple models to improve robustness or accuracy (e.g., bagging, boosting, stacking).
- Feature Drift: Shift in input distribution independent of target shift.
- Feature Engineering: Transforming raw data into representations that better expose predictive signal.
- Generalization: Ability of a model to perform well on unseen data drawn from the same distribution.
- High-Variance Model: Model exhibiting large performance fluctuations across data splits (overfitting tendency).
- Holdout Set: Final evaluation dataset isolated from all model selection activities.
- Hyperparameter: Configuration value not learned directly from data (e.g., learning rate, depth, regularization coefficient).
- Label Imbalance (Class Imbalance): Disproportionate representation of classes affecting learning dynamics.
- Leakage Audit: Structured review to detect data leakage sources (temporal, target, proxy, post-split joins).
- Loss Function: Optimization objective measuring discrepancy between predictions and targets.
- Overfitting: Model memorizes noise or idiosyncrasies of training data, degrading generalization.
- Regularization: Methods to constrain model complexity or parameter magnitude to reduce overfitting.
- Sampling Bias: Non-representative data collection leading to skewed performance in production.
- Underfitting: Model too simple to capture underlying structure; poor training and validation performance.

## 2. Deep Learning Fundamentals

- Activation Function: Non-linear transformation applied to neuron outputs enabling expressive modeling.
- Attention: Mechanism allowing models to weight different input elements adaptively per output token/position.
- Autoencoder: Neural architecture learning compressed latent representation via reconstruction objective.
- Batch Normalization: Technique normalizing intermediate activations to stabilize and accelerate training.
- Convolution: Local receptive field operation sharing weights spatially (foundational in CNNs).
- Embedding: Dense, low-dimensional representation of categorical, token, or multi-modal inputs.
- Gradient Clipping: Bounding gradient norm to stabilize training and prevent exploding gradients.
- Gradient Descent (Variants): Iterative optimization updating parameters based on loss gradient (SGD, Adam, Lion, Adafactor).
- Layer Normalization: Normalization across feature dimensions per example (ubiquitous in transformers).
- Latent Space: Learned internal representation capturing compressed semantics of inputs.
- Learned Positional Encoding: Trainable vector representations for sequence position (⇄ sinusoidal positional encoding).
- Masking: Selective suppression of tokens/positions to control information flow (e.g., causal mask).
- Parameter Efficient Fine-Tuning (PEFT): Adapting large models with minimal additional weights (LoRA, adapters, prompt tuning).
- Residual Connection: Identity shortcut allowing gradient flow and mitigating vanishing gradients.
- Transformer: Sequence architecture using self-attention instead of recurrence or convolution for global context modeling.

## 3. Large Language Models (LLMs)

- Alignment: Process of steering model behavior toward desired norms, safety, and usefulness (RLHF, DPO, constitutional).
- Context Window: Maximum number of tokens the model can condition on per request.
- Function Calling (Tool Invocation): Structured model output referencing externally executed tools or APIs.
- Hallucination: Confident output not grounded in training data or provided context.
- Instruction Tuning: Fine-tuning on task-formatted input–output pairs to improve following behavior.
- KV Cache: Stored key/value attention tensors reused across incremental generation to reduce latency.
- Long-Context Extension: Techniques enabling larger effective context (sliding window, attention sparsity, recurrence, chunk routing).
- Model Editing: Localized updates to internal representations to change specific factual associations without retraining.
- Prompt Compression: Techniques reducing prompt token count while preserving semantic grounding (summarization, distillation, embeddings clustering).
- Prompt Injection: Malicious or accidental override of intended instructions in a multi-source prompt.
- Prompt Template: Canonical structured prompt with slots for dynamic variables and system framing.
- Retrieval-Augmented Generation (RAG): Combining retrieval of external context with generative synthesis to ground responses.
- Self-Consistency: Sampling multiple reasoning paths and aggregating consensus for improved reliability.
- Structured Output Parsing: Constraining or validating generation against schemas (JSON schema, BNF grammar, function signatures).
- System Prompt: Foundational instruction establishing model role, constraints, and style.
- Temperature: Sampling parameter controlling exploration vs. determinism in token generation.

## 4. Natural Language Processing (NLP)

- Byte Pair Encoding (BPE): Subword tokenization algorithm merging frequent symbol pairs.
- Coreference Resolution: Identifying when different mentions refer to the same entity.
- Dependency Parsing: Extracting syntactic head-dependent relationships between words.
- Embedding Averaging: Simple sentence representation via mean of token embeddings (baseline technique).
- Language Modeling: Predictive modeling of token sequences (causal, masked, seq2seq variants).
- Named Entity Recognition (NER): Tagging spans referring to entities (people, orgs, locations, etc.).
- Semantic Similarity: Degree of shared meaning between text segments (often embedding cosine similarity).
- Sentiment Analysis: Classification of opinion polarity or affective tone.
- Tokenization: Converting raw text to discrete model-ingestible units (tokens).
- Word Sense Disambiguation: Determining the intended meaning of ambiguous words given context.

## 5. Computer Vision (CV)

- Augmentation: Synthetic transformations of images/video to improve generalization and robustness.
- Bounding Box: Rectangular region localizing an object instance in an image.
- Diffusion Model: Generative model learning to denoise progressively corrupted data samples.
- Instance Segmentation: Pixel-level delineation of individual object instances (⇄ semantic segmentation = class-level only).
- Multi-Modal Fusion: Integrating visual and non-visual modalities (text, audio, depth) for joint reasoning.
- Object Detection: Identification + localization of object instances within an image frame.
- Pose Estimation: Prediction of keypoint structure (e.g., human joints) from visual input.
- Vision Transformer (ViT): Transformer architecture applied to image patches instead of tokens.
- Zero-Shot Classification: Assigning labels not seen during supervised training (often via joint embedding spaces like CLIP).

## 6. Reinforcement Learning (RL)

- Actor-Critic: Architecture combining policy (actor) and value function (critic) for variance reduction.
- Exploration vs. Exploitation: Trade-off between discovering new reward pathways and leveraging known high-reward behavior.
- Offline RL: Training from static logged experience without further environment interaction.
- Policy Gradient: Optimization directly over policy parameters using gradient estimates of expected return.
- Reward Hacking: Emergent exploitation of reward function loopholes misaligned with true intent.
- Value Function: Estimator of expected cumulative return from a given state (or state-action pair).

## 7. MLOps & Productionization

- Blue/Green Deployment: Parallel environments enabling low-risk traffic switching during releases.
- Canary Release: Gradual rollout to a subset of users for early anomaly detection.
- Data Contract: Formal specification of schema, semantics, SLAs for data producers & consumers.
- Drift Monitoring: Continuous detection of distributional or performance shifts (data, embedding, label, concept).
- Feature Store: System for consistent feature computation, storage, governance, and serving (batch + online parity).
- Inference Gateway: Layer mediating request auth, routing, rate limiting, prompt rewriting, logging.
- Model Card: Structured documentation of model purpose, performance, limitations, ethical considerations.
- Model Lifecycle: Phases from ideation → development → evaluation → deployment → monitoring → retirement.
- Online vs. Batch Inference: Real-time per-request scoring vs. scheduled large-scale scoring jobs.
- Shadow Deployment: Silent parallel inference for validation without user impact.
- SLIs / SLOs / SLAs: Indicators, objectives, and contractual agreements for service reliability/performance.
- Tracing (Inference): End-to-end request instrumentation capturing timing, intermediate artifacts, retrieval hits.

## 8. Responsible AI & Ethics

- Adversarial Robustness: Resilience against crafted perturbations aimed at inducing misclassification or unsafe output.
- Fairness Metric: Quantitative measure of disparate impact across demographic groups (e.g., demographic parity, equalized odds).
- Harm Taxonomy: Categorization framework for potential negative impacts (physical, economic, psychological, representational).
- Human Oversight (Human-in-the-Loop): Structured intervention or approval in critical decision pathways.
- Red Teaming (AI Safety): Systematic probing for unsafe, biased, or policy-violating behavior.
- Safety Alignment: Alignment specifically focused on preventing harmful or disallowed outputs.
- Transparency Reporting: External disclosure of system capabilities, limitations, safety mitigations.
Protected Attributes: Features in a dataset that are legally protected from being a basis for discrimination (e.g., race, gender, religion, age).
- Demographic Parity (or Statistical Parity): A fairness metric that is satisfied if the model's prediction rates are the same across different groups defined by a protected attribute. E.g., the percentage of loan approvals is the same for men and women.
- Equalized Odds: A stricter fairness metric. It requires that the true positive rate and false positive rate are equal across different groups. This means the model performs equally well for all groups, conditioned on the actual outcome. E.g., of all the qualified male applicants and qualified female applicants, the same percentage are correctly approved.
- Intersectionality: The analysis of bias not just across single attributes (e.g., gender) but across their intersections (e.g., the model might be fair to men and women overall, but biased against women of a specific race).

## 9. Explainability & Interpretability

- Counterfactual Explanations: These explanations describe the smallest change to the input features that would flip the model's prediction. For example: "Your loan was denied. If your annual income had been $5,000 higher, your loan would have been approved." This is highly intuitive for end-users.
- Feature Attribution: Quantification of each feature's contribution to a specific prediction (e.g., SHAP, Integrated Gradients).
- Global vs. Local Explanation: Model-wide behavior characterization vs. single prediction rationale.
- Monotonic Constraint: Structural requirement ensuring prediction only moves in one direction with a feature.
- Partial Dependence Plot (PDP): Visualization of marginal effect of one (or two) features on model prediction.
- Surrogate Model: Interpretable approximation of a complex model for explanation purposes.
- SHAP (SHapley Additive exPlanations): A game theory-based approach to explain the output of any machine learning model. It calculates the contribution of each feature to a specific prediction. It's one of the most popular and robust model-agnostic XAI methods.
- LIME (Local Interpretable Model-agnostic Explanations): An algorithm that explains a single prediction by learning a simpler, interpretable linear model (like linear regression) around that specific prediction's neighborhood. It's great for local, intuitive explanations.


## 10. Edge AI & On-Device

- Dynamic Offloading: Adaptive decision to execute computation locally vs. remotely based on constraints (latency, battery).
- Federated Learning: Collaborative training across decentralized clients without centralizing raw data.
- Model Quantization: Reducing numerical precision (e.g., FP32→INT8) to shrink size and accelerate inference.
- Neural Architecture Search (NAS): Automated exploration of architectures optimized for constraints.
- Pruning: Removing redundant parameters/weights to compress model.
- TinyML: Ultra-low-power ML deployments on microcontrollers or constrained hardware.

## 11. Autonomous Systems & Robotics

- Behavior Planning: Mid-level decision layer translating perception into feasible action sequences.
- Localization: Estimation of agent's pose within an environment (often sensor-fusion-based).
- Perception Stack: Integrated subsystem performing detection, segmentation, tracking, mapping.
- Sensor Fusion: Combining multi-sensor inputs (LiDAR, radar, camera, IMU) for robust state estimation.
- Sim2Real Gap: Performance degradation when models trained in simulation are deployed in real environments.
- SLAM (Simultaneous Localization and Mapping): Concurrent environment mapping and agent localization.

## 12. Data Engineering for AI

- Bronze/Silver/Gold Layers: Multi-tier data refinement architecture (raw → cleaned/conformed → curated/feature-ready).
- Data Lineage: Traceable path of data transformations from origin to consumption.
- Delta Lake (or similar): Storage layer enabling ACID transactions + versioning on data lake.
- Embedding Pipeline: Workflow generating and persisting vector representations for downstream retrieval.
- Medallion Architecture: Layered design enabling quality and governance escalation.
- Orchestrator: System coordinating multi-step data + model workflows (Airflow, Dagster, Prefect, Temporal).

## 13. Vector Databases & Retrieval (RAG)

- Approximate Nearest Neighbor (ANN): Sub-linear search technique approximating nearest vector matches.
- Chunking Strategy: Segmentation approach for documents balancing semantic cohesion and retrieval granularity.
- Embedding Drift: Temporal change in embedding space affecting retrieval similarity quality.
- Hybrid Search: Combined sparse + dense (or multi-vector) retrieval aggregation for superior relevance.
- Metadata Filtering: Structured constraints applied to narrow candidate embedding sets before scoring.
- Re-Ranking: Secondary scoring stage refining initial retrieval candidates (e.g., cross-encoder, fusion strategies).
- Vector Store: Specialized system for storing and querying high-dimensional embeddings with indexing + filtering.

## 14. Prompt Engineering & Interaction Design

- Chain-of-Thought (CoT): Encouraging explicit intermediate reasoning steps to improve multi-step task accuracy.
- Guardrail: Enforcement mechanism constraining model output (policies, regex, classifiers, function-level filters).
- Instruction Hierarchy: Layered precedence (system > developer > user > tool context > memory) guiding resolution.
- Output Determinism Strategies: Techniques (low temperature, lexical constraints, beam search) to stabilize outputs.
- Prompt Chaining: Sequential multi-prompt orchestration where later prompts consume prior outputs.
- Role Priming: Framing model perspective (e.g., "You are a security auditor") to bias style and content.

## 15. Multi-Agent & Orchestrated Reasoning

- Agent Framework: Runtime coordinating tool invocation, memory, planning, and execution loops.
- Delegated Sub-Agent: Specialized agent with narrow capability domain invoked by a coordinator.
- Execution Trace: Logged structured record of agent steps, tool calls, observations, decisions.
- Planning Loop: Iterative reasoning step deciding next action (react, plan-react, tree search variants).
- Tool Abstraction Layer: Uniform interface exposing external capabilities (search, retrieval, computation) to agents.

## 16. Causal Inference

- Average Treatment Effect (ATE): Expected difference in outcome if population received vs. did not receive treatment.
- Backdoor Criterion: Condition for identifying causal effect by blocking confounding paths.
- Do-Operator: Formal intervention notation (do(X=x)) replacing natural assignment mechanism.
- Instrumental Variable: Variable influencing treatment but not outcome except via treatment pathway.
- Propensity Score: Probability of receiving treatment given covariates (used for matching/weighting).
- Synthetic Control: Constructed weighted combination of control units approximating counterfactual outcome.

## 17. Privacy & Security

- Adversarial Example: Input crafted to induce incorrect or unsafe model behavior with imperceptible change.
- Differential Privacy (DP): Privacy guarantee bounding influence of any single record on model output.
- Homomorphic Encryption: Cryptographic method enabling computation on encrypted data without decryption.
- Membership Inference Attack: Attempt to determine whether a specific record was in training data.
- Model Inversion Attack: Reconstruction of sensitive input features from model outputs.
- Secure Enclave Inference: Executing inference inside a hardware-isolated trusted execution environment.
- Secret Scoping: Principle of minimizing and isolating the blast radius of credential or API key exposure.
- Data Poisoning: A type of attack where an adversary injects corrupted data into the training set to compromise the final trained model's behavior.
- Out-of-Distribution (OOD) Generalization: A model's ability to perform reliably on data that comes from a different distribution than its training data. QuantPi tests for this to prevent models from failing silently when real-world data changes.
- Uncertainty Quantification (UQ): Measuring a model's confidence in its predictions. This is crucial for high-stakes decisions.
  - Aleatoric Uncertainty: Inherent randomness or noise in the data itself. It cannot be reduced by collecting more data.
  - Epistemic Uncertainty: Uncertainty due to the model's lack of knowledge, often because it hasn't seen enough data in a certain region of the feature space. This can be reduced with more data. A trustworthy model should know when it doesn't know.

## 18. Governance, Compliance & Risk

- Access Control Plane: Mechanisms enforcing identity, authorization, and segregation of duties.
- Auditability: Ability to reconstruct decision lineage and system behavior retrospectively.
- Model Registry: Central catalog of versioned model artifacts, metadata, lineage, approvals.
- Policy Enforcement Point (PEP): Interceptor where governance policies are applied (e.g., before deployment, before tool use).
- Risk Register: Structured inventory of identified risks with mitigation status and owners.
- Traceability Matrix: Mapping between requirements, controls, evaluations, and artifacts.
- AI TRiSM: AI Trust, Risk, and Security Management - A term popularized by Gartner. It refers to a governance framework and set of capabilities that ensure AI model reliability, fairness, security, and data protection.
- Model Risk Management (MRM): Originating from the financial services industry (e.g., the Federal Reserve's SR 11-7 regulation), this is a formal framework for managing the risks associated with using mathematical models.

## 19. Distributed & Scalable Training

- All-Reduce: Collective operation aggregating gradients across distributed workers.
- Checkpoint Sharding: Partitioning model state across storage units to reduce single-node bottlenecks.
- Data Parallelism: Replicating model across workers; each processes different data shard, gradients synchronized.
- Gradient Accumulation: Simulating larger batch size by accumulating gradients over micro-batches before update.
- Mixed Precision Training: Combining lower-precision arithmetic (FP16/BF16) with higher-precision accumulators for speed & memory efficiency.
- Model Parallelism: Splitting model layers/parameters across devices (pipeline, tensor, sequence parallel forms).
- ZeRO Optimization: Memory partitioning strategy reducing redundancy in optimizer states & gradients.

## 20. Evaluation & Metrics

- Calibration: Alignment between predicted probabilities and observed frequencies.
- Groundedness Score: Metric estimating factual consistency between model output and retrieved/context source.
- Latency Budget: Explicit allocation of total response time across pipeline phases.
- Precision / Recall / F1: Core classification metrics balancing false positives vs. false negatives.
- ROC AUC: Probability ranking positive higher than negative over random pairings.
- Token Efficiency: Useful content tokens divided by total generated tokens (cost optimization lens).
- Win Rate (A/B): Proportion of head-to-head comparisons where candidate output preferred over baseline.

## 21. Observability & Monitoring (Cross-Cutting)

- Golden Signals: Canonical core indicators (latency, traffic, errors, saturation) extended with hallucination, retrieval hit ratio for LLM systems.
- Log Schema (Structured): Canonical field design for inference events enabling downstream analytics & replay.
- Telemetry Correlation ID: Unique identifier linking all sub-events of a single logical request.
- Vector Store Health: Composite measure (index freshness, retrieval latency, recall, compaction status).

## 22. Emerging / Advanced Concepts

- Adaptive Routing: Dynamically selecting among multiple models/pipelines based on request features.
- Function-Calling Router: Classifier or policy selecting which tool/function set to expose per request.
- Multi-Vector Embedding: Representation using multiple subspace embeddings per document (e.g., title, body, metadata) for richer retrieval.
- Retrieval Fusion: Aggregating ranked lists from heterogeneous retrieval strategies (reciprocal rank fusion, weighted blending).
- Structured Knowledge Distillation: Transferring intermediate representation constraints (attention, logits, reasoning traces) to smaller model.

## 23. TO BE FILED

- Circuit: A specific pathway of neurons within a model that performs a single, understandable algorithmic function.
- Superposition: The phenomenon where a neural network stores more concepts ("features") than it has neurons by having single neurons represent multiple things at once.
- Dictionary Learning: A technique to decompose a model's complex internal state into a large "dictionary" of individually understandable features.

---

## Change Management

This glossary is versioned implicitly via repository history. Substantial conceptual shifts should reference ADR IDs in commit messages. New domain sections require justification in a short rationale note.

## Contribution Guidance

- Prefer adding missing high-impact operational terms before niche theory
- Avoid duplicate definitions; link to canonical location if overlap
- Keep definitions succinct (<2 sentences) unless disambiguation needed
- Use contrast markers (⇄) or related term notes when confusion risk is high

---

Feedback and refinement welcome—treat this as an evolving operational asset.
