<html><head></head><body><h1>What is Entropy?</h1>
<p><em>Entropy</em> is a measure of uncertainty, surprise, or irreducible description length. The exact meaning depends on the conceptual model of <strong>data</strong> you adopt. This page compares three influential paradigms—<strong>Shannon</strong>, <strong>Turing/Algorithmic</strong>, and a <strong>Hossack-style ontological</strong> lens—and shows how “entropy” fits (or doesn’t) in each.</p>
<hr>
<h2>TL;DR</h2>
<ul>
<li>
<p><strong>Shannon entropy</strong>: Average unpredictability of symbols from a source; equals the best achievable <strong>average code length</strong> when compressing those symbols.</p>
</li>
<li>
<p><strong>Algorithmic (Turing) entropy / Kolmogorov complexity</strong>: <strong>Shortest program length</strong> that outputs a specific object; measures its intrinsic compressibility.</p>
</li>
<li>
<p><strong>Ontological (Hossack-style)</strong>: Truths/facts don’t have entropy; <strong>our beliefs</strong> about which truth obtains do. Entropy here is <strong>epistemic</strong>, not ontological.</p>
</li>
</ul>
<hr>
<h2>1) Shannon Information Entropy (Communication Paradigm)</h2>
<p><strong>Setup.</strong> A random source emits symbols from an alphabet with probabilities (p(x)).</p>
<p><strong>Definition.</strong> (H(X) = -\sum_x p(x),\log_2 p(x)) bits.</p>
<p><strong>Meaning.</strong></p>
<ul>
<li>
<p><strong>Uncertainty</strong>: Higher when outcomes are more uniform and unpredictable.</p>
</li>
<li>
<p><strong>Coding Theorem</strong>: (H(X)) is the best achievable <strong>average</strong> number of bits per symbol for any (lossless) compressor matched to (p).</p>
</li>
</ul>
<p><strong>Use when</strong> you have (or posit) a <strong>probability model</strong> for your data source and care about <strong>transmission, compression, or rate–distortion</strong>.</p>
<p><strong>Example.</strong> A fair coin has (H=1) bit; a biased coin with (p(\text{Heads})=0.9) has (H\approx 0.469) bits.</p>
<hr>
<h2>2) Algorithmic Entropy (Turing/Computation Paradigm)</h2>
<p><strong>Setup.</strong> Data are finite strings. Explanations are programs running on a universal Turing machine (U).</p>
<p><strong>Definition.</strong> <strong>Kolmogorov complexity</strong> (K_U(x)): the length (in bits) of the shortest program that outputs (x) and halts.</p>
<p><strong>Meaning.</strong></p>
<ul>
<li>
<p><strong>Intrinsic structure</strong>: If (x) is highly regular, (K(x)) is small (short description). If (x) is patternless, (K(x)) is near (|x|) (incompressible).</p>
</li>
<li>
<p><strong>Distribution-free</strong>: No need to assume a source model; applies to <strong>individual</strong> objects.</p>
</li>
<li>
<p><strong>Bridge to Shannon</strong>: For computable distributions (P), typical strings satisfy (K(x) \approx -\log_2 P(x)) up to constants; expected (K) tracks Shannon code length.</p>
</li>
</ul>
<p><strong>Use when</strong> you care about <strong>model selection/MDL</strong>, <strong>structure discovery</strong>, or reasoning about the <strong>complexity of specific data</strong> without a trusted probabilistic source.</p>
<p><strong>Notes.</strong> (K(x)) is uncomputable in general; in practice we approximate via compressors (LZ, BWT, etc.) or MDL criteria.</p>
<hr>
<h2>3) Entropy under an Ontological (Hossack-style) View</h2>
<p><strong>Setup.</strong> Mathematical and logical structures (facts, propositions, states of affairs) exist <strong>independently</strong> of observation; truths are necessary or mind-independent.</p>
<p><strong>Claim.</strong> Entropy does <strong>not</strong> attach to the truths themselves (they don’t vary or “surprise”). Entropy attaches to <strong>our epistemic state</strong>—our probability distribution over which proposition/fact obtains.</p>
<p><strong>Meaning.</strong></p>
<ul>
<li>
<p>Entropy here measures <strong>ignorance/credence dispersion</strong> (agent-relative), not a property of the world’s abstract structures.</p>
</li>
<li>
<p>Once the truth is known, entropy about that proposition collapses to <strong>zero</strong>, though the truth itself didn’t change.</p>
</li>
</ul>
<p><strong>Use when</strong> clarifying the status of uncertainty in <strong>mathematics, logic, or ontology</strong>: entropy is a tool for agents, not a feature of necessary structures.</p>
<hr>
<h2>Unifying Picture</h2>

Question | Shannon | Algorithmic (Turing) | Ontological (Hossack-style)
-- | -- | -- | --
What is data? | Draws from a probabilistic source | A finite object/string for computation | A truth-bearing structure; facts/propositions
What is entropy? | Expected surprise / optimal average codelength | Shortest effective description of the specific object | Agent’s uncertainty over which truth obtains
Needs a distribution? | Yes | No | Only as a model of belief (credences)
Typical application | Communication, compression, channel capacity | MDL, anomaly detection, structure discovery | Epistemology of math/logic; clarifying agent ignorance


<hr>
<h2>Practical Guidance</h2>
<ul>
<li>
<p><strong>Have a source model?</strong> Use <strong>Shannon entropy</strong> (or cross-entropy) for coding, compression, and ML losses.</p>
</li>
<li>
<p><strong>No reliable model?</strong> Use <strong>algorithmic ideas</strong>: approximations to (K(x)) (compressors), MDL, description-length penalties.</p>
</li>
<li>
<p><strong>Doing foundations/philosophy?</strong> Be explicit: entropy quantifies <strong>your epistemic state</strong>, not the <strong>being</strong> of mathematical truths.</p>
</li>
</ul>
<hr>
<h2>Common Pitfalls &amp; Myths</h2>
<ul>
<li>
<p><em>“High entropy means randomness everywhere.”</em> Not necessarily: a deterministic <em>process</em> can produce a distribution with high entropy over outputs.</p>
</li>
<li>
<p><em>“Entropy is always about thermodynamics.”</em> In data contexts, it’s about <strong>information</strong> (though there are deep links via statistical mechanics).</p>
</li>
<li>
<p><em>“Kolmogorov complexity is computable.”</em> It isn’t; you must <strong>approximate</strong>.</p>
</li>
</ul>
<hr>
<h2>Worked Micro‑Examples</h2>
<ol>
<li>
<p><strong>Shannon</strong>: Alphabet {A,B} with (p(A)=p(B)=1/2) ⇒ (H=1) bit. With (p(A)=0.9), (H\approx 0.469) bits.</p>
</li>
<li>
<p><strong>Algorithmic</strong>: The string <code>010101...</code> (length 1,000) has a tiny description: “print ‘01’ 500 times.” (K(x)) ≪ 1,000. A typical random 1,000‑bit string has (K(x)) ≈ 1,000.</p>
</li>
<li>
<p><strong>Ontological</strong>: The proposition “There are infinitely many primes” has no entropy. <strong>Your</strong> credence about its truth might once have had positive entropy; after learning Euclid’s proof, your credence distribution collapses.</p>
</li>
</ol>
<hr>
<h2>See Also</h2>
<ul>
<li>
<p>Cross-entropy &amp; KL divergence</p>
</li>
<li>
<p>Mutual information &amp; channel capacity</p>
</li>
<li>
<p>Minimum Description Length (MDL)</p>
</li>
<li>
<p>Entropy in statistical mechanics (Boltzmann/Gibbs)</p>
</li>
</ul>
<hr>
<h2>Further Reading (short list)</h2>
<ul>
<li>
<p>Shannon, C. E. (1948). <em>A Mathematical Theory of Communication</em>.</p>
</li>
<li>
<p>Cover &amp; Thomas. <em>Elements of Information Theory</em>.</p>
</li>
<li>
<p>Li &amp; Vitányi. <em>An Introduction to Kolmogorov Complexity and Its Applications</em>.</p>
</li>
<li>
<p>Grünwald. <em>The Minimum Description Length Principle</em>.</p>
</li>
<li>
<p>(Foundations) Discussions on facts/propositions, mereology, and complex unities; relations between truth and structure.</p>
</li>
</ul></body></html>



<html><head></head><body><p>Think of “entropy” as a yardstick for <strong>uncertainty or description length</strong>—but what counts as “uncertainty” depends on the model of data you’re using.</p>
<h2>Snapshot: entropy across three paradigms</h2>

Paradigm | What “data” is | What “entropy” measures
-- | -- | --
Shannon (communication/information theory) | Symbols drawn from a probabilistic source | Average unpredictability of symbols: $(H(X)=-\sum_x p(x)\log p(x))$ . Also the best achievable average code length per symbol.
Turing (computation/description/algorithmic) | Finite strings processed by a (universal) Turing machine | Algorithmic entropy = Kolmogorov complexity: the length of the shortest program that outputs the string. Measures irredundant information / incompressibility of an individual object.
Hossack (ontological, truth-based structures) | Truths about complex unities (facts/propositions/states of affairs) that exist independently of us | Entropy is not intrinsic to these truths. At most it’s epistemic: a measure of our credence-distribution over which fact obtains—uncertainty in us, not in the structure itself.


<hr>
<h2>How to justify “entropy” in Turing’s framework</h2>
<p>Turing gives you a <strong>computational microscope</strong>: data are strings; explanations are programs. This naturally leads to <strong>algorithmic information theory</strong>:</p>
<ol>
<li>
<p><strong>Fix a universal Turing machine (U).</strong><br>
For any finite string (x), its <strong>Kolmogorov complexity</strong> (K_U(x)) is the length (in bits) of the shortest input (p) such that (U(p)=x).</p>
</li>
<li>
<p><strong>Interpretation.</strong></p>
<ul>
<li>
<p>(K(x)) is the <strong>minimal description length</strong> of (x).</p>
</li>
<li>
<p>If (x) has patterns, you can describe it concisely; if not, (K(x)) is about the length of (x) itself (it’s <strong>algorithmically random</strong>).</p>
</li>
</ul>
</li>
<li>
<p><strong>Why call this “entropy”?</strong></p>
<ul>
<li>
<p>In Shannon’s world, entropy is <strong>expected code length under a known distribution</strong>.</p>
</li>
<li>
<p>In Turing’s world, when no reliable distribution is known, <strong>(K(x))</strong> plays the role of an <strong>individual-sequence entropy</strong>: the <strong>best-possible codelength</strong> any computable compressor can achieve on that specific (x).</p>
</li>
<li>
<p>Coding theorems connect the two: for a computable distribution (P), the <strong>expected</strong> (K(x)) over (P) tracks Shannon codelengths (roughly, $(K(x)\approx -\log P(x))$ up to constants). Thus <strong>algorithmic entropy generalizes Shannon’s</strong> from distributions to single objects.</p>
</li>
</ul>
</li>
</ol>
<p>So, <strong>Turing justifies entropy</strong> by replacing probabilities with <strong>program-length optimality</strong>. Entropy becomes <strong>“how short can the best explanation be?”</strong>—fully aligned with the Turing paradigm of data as inputs to computation.</p>
<hr>
<h2>Where does that leave Hossack?</h2>
<p>Hossack grounds mathematics and sets in <strong>truth-bearing complex unities</strong> (facts, propositions, states of affairs). On this view:</p>
<ul>
<li>
<p>The relevant structures (numbers, orders, sets in an NFU-style model, etc.) exist <strong>necessarily</strong>; truth is secured by the correspondence of beliefs/statements to these unities.</p>
</li>
<li>
<p><strong>Entropy doesn’t attach to the structures</strong> (they’re not chancy). It can only attach to <strong>our uncertainty over which truth/fact obtains</strong>, i.e., to a <strong>probability distribution over propositions</strong> we entertain. In other words, entropy is <strong>epistemic bookkeeping</strong> for agents navigating an ontologically fixed landscape.</p>
</li>
</ul>
<p>If you like a slogan:</p>
<blockquote>
<p><strong>Shannon</strong>: entropy is about <em>surprise when symbols arrive.</em><br>
<strong>Turing</strong>: entropy is about <em>how short the best explanation is.</em><br>
<strong>Hossack</strong>: entropy is about <em>our ignorance,</em> not the facts themselves.</p>
</blockquote>
<hr>
<h2>Bonus: fitting the pieces together</h2>
<ul>
<li>
<p>Use <strong>Shannon entropy</strong> when you have (or posit) a source distribution and care about <strong>coding/communication</strong>.</p>
</li>
<li>
<p>Use <strong>algorithmic (Turing) entropy</strong> when you care about <strong>model selection, MDL, or intrinsic structure</strong> of particular data objects—no distribution assumed.</p>
</li>
<li>
<p>Use a <strong>Hossack-style lens</strong> to remind yourself that whatever entropy you compute is about <strong>agents and access</strong>, not about <strong>being</strong>. The structures you learn about don’t fluctuate; <strong>your knowledge does</strong>.</p>
</li>
</ul>
