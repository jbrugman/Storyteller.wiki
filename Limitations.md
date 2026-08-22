While open-source local LLMs (even in the mid-weight 26B–35B parameter range) have improved drastically, they still hit hard architectural and capacity ceilings when tracking detailed, multi-entity states over long contexts.

Here is a summary in English of why local LLMs fail at complex context enforcement, such as swapping character traits (e.g., falsely assigning the "guitarist" role to Mike instead of Chris):

- *Limited Parameter Capacity for Entity Mapping*: A 26B/35B model has a restricted number of attention heads dedicated to high-dimensional state tracking. When storing complex YAML-like relational trees, the model frequently suffers from "entity bleeding," where attributes (e.g., "guitarist") disconnect from their primary entity ("Chris") and attach to the most active subject in the immediate generation window ("Mike").

- *Superficial Context Retrieval (Lost in the Middle)*: Local models often process system prompts or long YAML blocks as background tokens rather than strict database constraints. Information tucked in the middle of long prompts gets diluted by the attention mechanism, causing the model to prioritize conversational flow and local token probability over hard structured data.

- *Instruction Drift & Rule Overriding*: System prompts and explicit guardrails are soft constraints in transformers, not hard programming rules. Under creative text generation, auto-regressive decoding favors narrative momentum and high-probability language patterns over strict negative constraints, rendering system rules ineffective over extended outputs.

- *Supervised Fine-Tuning (SFT) Bias*: Most local models are heavily fine-tuned on general storytelling or chat datasets where common tropes (e.g., "the male lead is in the band") are mathematically overrepresented. When a model experiences even a slight drop in attention accuracy, it defaults to these training tropes.

- *Lack of Active State-Verification*: Unlike multi-agent enterprise setups, local models generate output in a single forward pass. They lack built-in secondary checking passes to validate generated attributes against the source schema before outputting text.

## Potential Mitigations

*Flatten the State Schema*: Instead of nested YAML structures, use explicit, flat sentences in the context (e.g., "Chris is the ONLY guitarist in the band. Mike is NOT a guitarist.").

*Pre-fill / Post-Processing Logic*: Run a lightweight secondary local pass (e.g., a fast 8B model or regex validator) specifically tuned to flag character trait inconsistencies before displaying the output.