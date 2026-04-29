# Laundered Consensus

**How language models turn political assumption into neutral fact**

*Elian Cristi Florescu — April 2026*

---

## Introduction

A large language model (LLM) responding to a political question is doing more than it appears. It does not merely reproduce information from its training corpus — it reproduces the corpus's implicit hierarchy too: what counts as centre, what counts as fringe, what counts as extremist and what counts as moderate. This hierarchy is not produced by the model. The model inherits it.

This article describes the mechanism by which that inheritance becomes invisible — that is, the way a heavily loaded political opinion ends up being delivered with the air of objectivity. I call the result *laundered consensus*. To break it down, I synthesise six theoretical traditions which, each at a different level of analysis, have described the same phenomenon.

## 1. Representational bias

At the engineering level, the problem is well documented. Bender *et al.* (2021) showed that large language models encode hegemonic views because they take up the statistical distribution of the corpus without critical filtering. Subgroups with high textual output — Western academia, Anglophone press, English Wikipedia — are over-represented. Subgroups with low output — minority languages, non-Western perspectives, marginalised political movements — are under-represented. The model does not decide what is normal; it repeats what has been called normal by more authors with more words. The label does not arrive with an argument. It arrives with volume.

## 2. The availability heuristic and anchoring

Tversky and Kahneman (1973) described the availability heuristic: people estimate the frequency of an event by how easily an example comes to mind. Applied to language, the mechanism produces predictable effects. The word "extremist" attached five hundred times to movement A and zero times to movement B produces, for anyone processing the volume, the impression that A is objectively extremist and B is not. Tversky and Kahneman (1974) also described anchoring: the first reference point encountered remains the benchmark, and subsequent judgements adjust insufficiently away from it.

An LLM is an availability-heuristic machine without an internal correction mechanism. It does not ask itself whether the distribution is justified. It repeats the anchored reference and presents it as a centred position.

## 3. Paradigm capture

Kuhn (1962) showed that science does not progress by linear accumulation but through paradigms — frames of shared assumptions inside which certain questions become unaskable. Those inside the paradigm do not see it as a paradigm; they see it as reality. Only someone from outside, or someone after a rupture, observes the frame as such.

A language model operates entirely within the dominant paradigm of its corpus. It cannot step back because there is no outside. Terms such as "cordon sanitaire against the far right", "democracy promotion" or "fighting disinformation" each have a specific political history, yet they are presented as neutral descriptions. The model does not see their historical contingency (Kuhn, 1962, p. 111).

## 4. The idols of the marketplace

Bacon (1620) classified the sources of error into four kinds of idols. *Idola fori* — the idols of the marketplace — are those imposed through ordinary language. Words bring with them associations the speaker inherits without examining them. Common language is not neutral; it is historical sediment.

An LLM inherits all idols of the marketplace simultaneously, in doses proportional to their frequency in the text. "Populism" sounds bad; "pluralism" sounds good — not because a formal argument has been made, but because the associations have been laid down by thousands of prior texts. The model reproduces the sediment (Bacon, 1620).

## 5. Cultural hegemony and the manufacture of consent

Gramsci (1971) called *cultural hegemony* the way the dominant class produces common sense — that set of assumptions which even opponents treat as natural. Hegemony does not work by coercion; it works by saturation. It becomes the air.

Herman and Chomsky (1988) operationalised the idea for Western media in their "propaganda model", with five filters: concentrated media ownership, dependence on advertising, dependence on official sources, *flak* (the punitive reaction of powerful actors), and shared ideology. Information passes through these filters before it becomes "ordinary news" (Herman and Chomsky, 1988, p. 2).

The training corpus of an LLM is the end product of these filters. The model does not see raw information — it sees information that has already been processed. It then reprocesses it, compressing it into statistical patterns that confirm the original filters. It is a sixth filter, on top.

## 6. The view from nowhere

Nagel (1986) called *view from nowhere* the epistemic claim to know the world from no point of view — a claim he thought necessary but impossible. Knowledge always comes from somewhere. Denial of positioning is itself a form of positioning.

LLMs literally embody this claim. The "neutral" answer they deliver is heavily positioned: it comes from the place with the highest textual density, that is, from the institutions with the most money and the most exposure. Denying this is not epistemic honesty — it is camouflage (Nagel, 1986, pp. 5–6).

## Synthesis: the laundered consensus

The six mechanisms operate simultaneously and reinforce one another. Representational bias supplies the data (Bender *et al.*, 2021). The availability heuristic naturalises it (Tversky and Kahneman, 1973). Paradigm capture renders it unexaminable (Kuhn, 1962). The idols of the marketplace bury it in language (Bacon, 1620). Cultural hegemony legitimises it (Gramsci, 1971; Herman and Chomsky, 1988). The pretence of objectivity disguises it (Nagel, 1986).

I call the result *laundered consensus*, by analogy with money laundering: a heavily loaded political opinion — who counts as extremist and who does not, what counts as democracy and what does not — passes through so many institutional and statistical layers that, on the way out, it looks like a clean fact. It has lost the trace of its origin.

The antidote is not forced symmetry — the reflex to "look at the other side too" — because forced symmetry reproduces the frame. The real antidote is direct scrutiny of the actor with the greatest institutional power at any given moment. Who pays, who translates, who distributes, who awards prizes. Not because funding automatically invalidates an argument, but because the structure of funding is itself an unstated argument.

For the user of an LLM, this means a single pragmatic rule: treat the "neutral" answer as a positioned hypothesis, not a conclusion. Ask where it comes from. Ask the model to expose its sources. If it refuses or cannot, strip the answer of its air and examine the skeleton. There, usually, you will find who paid for the words.

---

## References

Bacon, F. (1620) *Novum Organum*. London: John Bill.

Bender, E.M., Gebru, T., McMillan-Major, A. and Shmitchell, S. (2021) 'On the Dangers of Stochastic Parrots: Can Language Models Be Too Big?', in *Proceedings of the 2021 ACM Conference on Fairness, Accountability, and Transparency*. New York: ACM, pp. 610–623.

Gramsci, A. (1971) *Selections from the Prison Notebooks*. Edited and translated by Q. Hoare and G.N. Smith. London: Lawrence and Wishart.

Herman, E.S. and Chomsky, N. (1988) *Manufacturing Consent: The Political Economy of the Mass Media*. New York: Pantheon Books.

Kuhn, T.S. (1962) *The Structure of Scientific Revolutions*. Chicago: University of Chicago Press.

Nagel, T. (1986) *The View from Nowhere*. New York: Oxford University Press.

Tversky, A. and Kahneman, D. (1973) 'Availability: A heuristic for judging frequency and probability', *Cognitive Psychology*, 5(2), pp. 207–232.

Tversky, A. and Kahneman, D. (1974) 'Judgment under uncertainty: Heuristics and biases', *Science*, 185(4157), pp. 1124–1131.

---

*Licence: this essay is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt with attribution.*
