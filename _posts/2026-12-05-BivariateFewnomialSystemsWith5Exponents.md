---
layout: post
title: "Cubo, how few positive zeros can a bivariate fewnomial system with five exponents have?"
author: "Josué Tonelli-Cueto"
description: "We provide a bivariate fewnomial system with five exponents that has 8 positive zeros. We also announce (subject to verification of the proof) that this is the maximum number of positive regular zeros such a system can have, while also reporting and reflecting about the process."
excerpt: "We provide a bivariate fewnomial system with five exponents that has 8 positive zeros. We also announce (subject to verification of the proof) that this is the maximum number of positive regular zeros such a system can have, while also reporting and reflecting about the process."
image: "../imgs/BivariateFewnomialSystemsWith5Exponents.png"
date: 2026-12-05 12:00:00
categories:
- mathematics
- working with Cubo
tags:
- fewnomial theory
- my life as a mathematician
lang: en
#lang: es
#lang: eu
#lang: de
#lang:fr
published: true
---

Kushnirenko's conjecture (or Kushnirenko's Hypothesis if we keep the nomenclature of Kushnirenko's Hypothesis III) is one of these conjectures that started almost as a playful wordplay[^LetterToSottile]. Paraphrasing Kushnirenko, the rationale behind the conjecture is as follows:

> We know that poly-nomials (много-члены) have a lot of (i.e. много) roots,
> so probably few-nomials (мало-члены) have only a few (i.e. мало) roots.

Surprisingly, such wordplay turns out to be true: polynomial systems with few monomials (baptized as _fewnomial_[^fewnomial] systems by Kushnirenko) must have only a few real zeros. In other words, we can constrain the 'combinatorics' of the real zero set of a real polynomial system by the number of different monomials of such a system independently of their degree, unlike in the complex case. Kushnirenko's conjecture asks how tight we can make this constraint.

[^fewnomial]:  The term 'fewnomial' comes from the following etymological path: poly-nomials $\to$ много-члены (many terms) $\to$ мало-члены (few terms) $\to$ fewnomial. An alternative could have been 'oligonomial', but Kushnirenko chose 'fewnomials' by translating 'мало-члены' directly from Russian to English term by term. In my opinion, 'fewnomial' is a better term, particularly in Spanish where it becomes 'poconomio', which has a certain sound to it.

Compressing the above into just an informal question, we can formulate Kushnirenko's conjecture informally as:

> How few positive regular zeros[^poszerosremark] can a fewnomial system have?

[^poszerosremark]:  The reader unfamiliar with fewnomial theory will wonder why the fuck we are focusing on positive regular zeros. This is just a consequence of the following three reductions: (1) We can easily restrict attention to counting only the positive zeros (i.e., zeros with all their components positive) as bounding the number of such zeros bounds the number of real zeros. Further, it allows us to ignore factors of the form $X_i$ that might give a whole hyperplane of real solutions. (2) To avoid getting an infinite count due to positive-dimensional components, we focus on counting the number of positive isolated zeros of the fewnomial system. (3) By increasing the number of exponents at most quadratically (from $t$ to $t(t+1)/2$), we can reduce the problem of counting positive isolated zeros to that of counting positive regular zeros of a system with $n$ equations in $n$ variables.

In this post, I report the main findings by Cubo[^Cubo] on this question for bivariate fewnomial systems with five exponents, which was the smallest case for which an exact bound was missing. As of today, Kushnirenko's conjecture remains open even in the bivariate (two variables!) case.

[^Cubo]:  'Cubo' is the name I give to my AI assistant. This name is a reference to the collective persona of [_Laboria Cuboniks_](https://laboriacuboniks.net/) that authored [the Xenofeminist Manifesto](https://laboriacuboniks.net/manifesto/). For now, I use OpenAI's ChatGPT and many of the findings here were found using the model _Astra_ at _Ultra_ effort. I note that although I see LLMs as AI tools, I will still humanize them and treat them as human. Further, how should we act regarding authorship or discovery? Part of this post (more so in the footnotes) is precisely about this.

# What precisely does Kushnirenko's Conjecture say?

Being as explicit as we can, Kushnirenko's conjecture asks how large
<div>
\[
Z_+(t,n):=\max\,\text{number of positive regular solutions of }f
\]
</div>
can be
where $f$ runs over fewnomial systems with $t$ exponents in $n$ variables, i.e., systems of the form
<div>
\[
f:\left\{
\begin{aligned}
c_{1,1}X^{\alpha_1}+\cdots+c_{1,t}X^{\alpha_t}&=0\\
\vdots\,\,\,\cdots\,\,\,\vdots&\,\,\vdots\\
c_{n,1}X^{\alpha_1}+\cdots+c_{n,t}X^{\alpha_t}&=0\\
\end{aligned}
\right.
\]
</div>
where the $c_{i,j}\in \mathbb{R}$ are the coefficients and the $\alpha_1,\ldots,\alpha_t\in\mathbb{N}^n$ are the exponents[^realexponent] (and we have $X^{\alpha}:=X_1^{\alpha_1}\cdots X_n^{\alpha_n}$).

[^realexponent]:  We can allow real exponents with no issue. On the one hand, $x^\alpha$ makes sense for a positive $x$ even with real $\alpha$. On the other hand, allowing real exponents does not change the value of $Z_+(t,n)$ because a sufficiently small perturbation of the exponents turns real exponents into rational ones (without changing the number of positive regular zeros by the implicit function theorem). These rational exponents can then be turned into integer exponents by a change of variables and then into non-negative integer exponents by multiplying the equations by appropriate monomials.

In this way, Kushnirenko's conjecture formally asks the following:
<div>
\[
\text{Are there universal }C>0\text{ and }k>0\text{ such that }Z_+(t,n)\leq (Ct)^{kn}\text{?}
\]
</div>
According to Kushnirenko's conjecture, the number of positive regular zeros cannot be very large for a fewnomial system. Further, this is a phenomenon usually observed in polynomial systems coming from applications (such as chemical reaction networks). These systems are naturally fewnomial (or, as it is more commonly said, sparse) and one observes that typically the number of positive/real zeros tends to be a lot smaller than the number of complex zeros. This fact motivates Kushnirenko's conjecture from the applied side.

Now, what has been the progress so far? In the univariate case, the so-called _Descartes' Rule of Signs_[^Descartes] gives
<div>
\[
Z_+(t,1)= t-1.
\]
</div>
However, as everyone who has worked with polynomials knows, there is a big difference between univariate and multivariate polynomials. Fortunately for us, Khovanskii extended this result to higher dimensions, using a version of Rolle's theorem on algebraic curves, in his book _Fewnomials_[^FewnomialBook]. Unfortunately, his bound,
<div>
\[
Z_+(t,n)\leq 2^{\binom{t-1}{2}}(n+1)^{t-1},
\]
</div>
is not enough to conclude Kushnirenko's conjecture, although it establishes that the number of real isolated zeros can be bounded by a quantity that does not depend on the degree of the monomials (the geometry of the support of the system, manifested through the volume of the Newton polytope) but only on the number of monomials (the combinatorics of the support of the system). Later on, Bihan and Sottile[^BihanSottileBound] significantly improved Khovanskii's bound as follows:
<div>
\[
Z_+(t,n)\leq \frac{\mathrm{e}^2+3}{4}2^{\binom{t-n-1}{2}}n^{t-n-1}.
\]
</div>
Their bound has the advantage that for $t=n+k$, with $k$ fixed, this bound is polynomial in $n$, which provides a good bound for fewnomial systems with just a few more terms than the number of variables. The latter is important for some applications.

Despite the above progress[^history], the bivariate case remains open[^prob]. As of today, the following question (a very restricted version of Kushnirenko's conjecture) remains unanswered:
<div>
\[
\text{Are there }A>0\text{ and }\alpha>0\text{ such that }Z_+(t,2)\leq At^{\alpha}\text{?}
\]
</div>

[^LetterToSottile]: Kushnirenko, A. (2008, February 26). [Letter to Frank Sottile](https://franksottile.github.io/research/pdf/Kushnirenko.pdf).

[^Descartes]: Descartes, R. (1637). La géométrie. In *Discours de la méthode pour bien conduire sa raison, et chercher la vérité dans les sciences* (pp. 297–413). Jan Maire.

    Note that this is the appendix about geometry in Descartes' infamous _Discourse on the Method_. One can find the rule of signs (saying that the number of positive solutions is at most the number of sign changes (ignoring zero coefficients)) in [book III, p. 373](https://fr.wikisource.org/wiki/Page:Descartes_-_Discours_de_la_m%C3%A9thode,_%C3%A9d._1637.djvu/457).

[^FewnomialBook]: Khovanskii, A. G. (1991). *Fewnomials* (S. Zdravkovska, Trans.). American Mathematical Society. [doi:10.1090/mmono/088](https://doi.org/10.1090/mmono/088)

    Curiously, although this book is published as an AMS translation, the AMS edition was published before the Russian version. This is not surprising as 1991 is the year of the fall of the Soviet Union.

[^BihanSottileBound]: Bihan, F., & Sottile, F. (2007). New fewnomial upper bounds from Gale dual polynomial systems. *Moscow Mathematical Journal, 7*(3), 387–407. [doi:10.17323/1609-4514-2007-7-3-387-407](https://doi.org/10.17323/1609-4514-2007-7-3-387-407)

    The general bound is in the main theorem. They have a sharper bound in Theorem 3.10 when $t-n=3$.

[^history]:  The history of fewnomial theory is fascinating. I really recommend reading _Kushnirenko's Letter to Frank Sottile_[^LetterToSottile] to get a hold of it or my own account in Appendix F of my PhD thesis ([doi:10.14279/depositonce-9453](https://doi.org/10.14279/depositonce-9453)). Particularly interesting is the story of the Soviet mathematician Konstantin A. Sevastyanov who provided a counterexample to the first form of Kushnirenko's conjecture (this is the reason the current form asks for the bound to be polynomial in $t$ instead of proposing a concrete exponent, although Kushnirenko didn't intend the original bound to be interpreted precisely) and proved a weaker form of the bivariate Kushnirenko's conjecture in which the bound depends on the degree of one of the polynomials and the number of monomials of the other one. Unfortunately, Sevastyanov died tragically in the early 80s and his work was lost to time. It was not until 2015 that Koiran, Portier and Tavenas (see [doi:10.1007/s00454-014-9642-1](https://doi.org/10.1007/s00454-014-9642-1)) found a proof of this weaker version of the bivariate conjecture, which they did with a bound polynomial in the degree of the first polynomial and the number of terms of the second one.

[^prob]:  Here, I will just mention that although Kushnirenko's conjecture is still open, its random version (asking whether the average number of positive zeros of a random system with independent centered Gaussian coefficients admits such a bound) was settled by work I did together with Peter Bürgisser, Alperen A. Ergür and Máté L. Telek (see [doi:10.1137/25M1734191](https://doi.org/10.1137/25M1734191) and references therein).

# Bivariate Fewnomial Systems with Five Exponents: The State of the Art

In the bivariate case, it is very easy to show
<div>
\[
Z_+(1,2)=Z_+(2,2)=0\text{ and }Z_+(3,2)=1.
\]
</div>
With some more effort, Bihan[^BihanCircuits] worked out the theory of fewnomials supported on circuits and so the bivariate case with four exponents:
<div>
\[
Z_+(4,2)=3.
\]
</div>
In this way, the next non-trivial case to explicitly determine is the case of five exponents. In this case, the state of the art was
<div>
\[
7\leq Z_+(5,2)\leq 15.
\]
</div>
Bihan and Sottile[^BihanSottileBound] provided the upper bound, as a special case when $t-n-1=2$. El Hilany[^ElHilanyExample] established the lower bound. Using tropical geometry, he showed that, for $\gamma>\alpha>0$ and $t>0$ sufficiently small, the system
<div>
\[
\left\{
\begin{aligned}
-1 + X^6 + X^3Y^6 - t^\alpha X^{-14}Y^7 &= 0,\\
-1 + 0.36008\,t^{\gamma} + X^6
   + (1-0.36008\,t^\alpha)X^3Y^6
   - \left(\frac{44}{31}\right)^{5/6} t^\alpha X^{-12}Y^9 &= 0.
\end{aligned}
\right.
\]
</div>
has 7 positive zeros. Despite serious efforts, we haven't seen progress[^BihanAIpapercomment] on the general bounds for $Z_+(5,2)$ since El Hilany improved the lower bound around 10 years ago.

[^BihanCircuits]:  Bihan, F. (2007). Polynomial systems supported on circuits and dessins d’enfants. *Journal of the London Mathematical Society, 75*(1), 116–132. [doi:10.1112/jlms/jdl013](https://doi.org/10.1112/jlms/jdl013)

[^ElHilanyExample]:  El Hilany, B. (2018). Constructing polynomial systems with many positive solutions using tropical geometry. *Revista Matemática Complutense, 31*(2), 525–544. [doi:10.1007/s13163-017-0254-1](https://doi.org/10.1007/s13163-017-0254-1).

[^BihanAIpapercomment]: Bihan's recent arXiv preprint cited below has brought some progress for special classes of bivariate fewnomial systems with five exponents. However, it does not improve the general upper bound.

    Bihan, F. (2026). *Descartes’ rule of signs for polynomial systems* [Preprint]. arXiv. [doi:10.48550/arXiv.2610.06435](https://doi.org/10.48550/arXiv.2610.06435)


# Cubo, find fewnomial systems with five exponents and many positive zeros!

As part of my experimentation with cyborg-mathematics, I just asked Cubo to try to improve the existing bounds on bivariate fewnomial theory. Surprisingly, Cubo found a horrible bivariate fewnomial system with five exponents[^horriblesystem] and 8 positive zeros, improving El Hilany's lower bound. Of course, I wanted a nicer system, so I just asked Cubo to provide one with small integer coefficients and non-negative exponents—no matter what your preferred LLM outputs, you should never assume it is the best it can output. It did so and it provided the following system
<div>
\[
\left\{
\begin{aligned}
1 + 8X^{35}Y^4 - 9X^{26}Y^3 - 4X^3Y^{26} &= 0\\
1 + 8X^4Y^{35} - 4X^{26}Y^3 - 9X^3Y^{26} &= 0
\end{aligned}
\right.
\]
</div>
which has 8 positive regular zeros[^eightzeros]. It is interesting to observe that all the examples with 8 positive zeros found so far have as Newton polygon a triangle, where the two non-vertex exponents are in the interior (although very near to the edge).

Initially, Cubo claimed an upper bound of 10 using a refinement of Rolle's theorem argument. Of course, at that moment, I got greedy and I just asked Cubo to keep looking either for a fewnomial system with five exponents and more positive zeros or a better upper bound, as we were (if Cubo was right) in a very narrow gap: $8\leq Z_+(5,2)\leq 10$. After continuing to encourage Cubo to keep looking[^promptssearch], Cubo claimed the following (after a total of around 190 minutes of work by the _statistical machine_):
<div>
\[
Z_+(5,2)=8.
\]
</div>

However, the original proof by Cubo was very unreadable: it just described the path of discovery. Cubo provided me with a PDF report of 72 pages! Of course, as said before, I asked Cubo to simplify the proof and improve the exposition[^promptsreport] obtaining a 22-page report (after 23 minutes of reworking it). As of today, even though I have a reasonably sized report, the proof seems to be fairly tedious. I hope to verify and simplify this proof, alone or with collaborators, and prepare an arXiv preprint a clear exposition after I (or we) have managed to digest the argument[^report]. I also hope that this digestion will provide new insights in fewnomial theory.

[^horriblesystem]: The system found by Cubo was the following one:

    <div>
    \[
    \left\{
    \begin{aligned}
    0.0354742482461707\,(XY)^M
    + 0.9684828186916824\,P
    - 0.0039570669378531\,Q
    - X^{2M}Y^M &= 0 \\
    2.1054493767080848\,(XY)^M
    - 1.2028720314829424\,P
    + 0.0974226547748576\,Q
    - X^M Y^{2M} &= 0
    \end{aligned}
    \right.
    \]
    </div>

    where $M=10^{16}$, $P=X^{20205332848350586}Y^{9999811484417827}$ and $Q=X^{9696253842981499}Y^{29176571577477788}$. I definitely cannot conceive how such a system was found!

[^eightzeros]:  Out of the eight positive zeros, two are on the diagonal and six off the diagonal.

    For the diagonal, we substitute $(r,r)$, reducing to the polynomial $1-13r^{29}+8r^{39}$. We can easily see that this polynomial has two positive zeros, as it has at most two by Descartes' rule of signs and it has at least two because it is positive at $r=0$ and as $r\to\infty$ and negative at $r=1$.

    For the off-diagonal, substitute $(x,wx)$ with $w\neq 1$. Then, subtracting the two equations (and so eliminating the constant term), we get

    <div>
    \[
    x^{10}=\frac{5}{8w}\frac{w^{23}-1}{w^{31}-1}.
    \]
    </div>

    Substituting this back in one of the equations, we get the polynomial

    <div>
    \[
    8^{29}S_{31}(w)^{39}
    -5^{29}w\,S_{23}(w)^{29}
    \bigl(4S_{54}(w)+9w^{23}S_8(w)\bigr)^{10}
    \]
    </div>

    where $S_k(w):=1+w+\cdots+w^{k-1}$. By the symmetry (exchanging $X$ and $Y$ does not change the system), we only need to find the zeros $w>1$ of such a polynomial. Doing the change $w=r+1$, we can see that $S_k(r+1)=((r+1)^k-1)/r$ has only positive coefficients. Using this fact, it is not difficult to see that the above 1170-degree polynomial after the change $w=r+1$ has three sign changes in its coefficients with respect to $r$. Thus, by Descartes' rule of signs, we can see it has at most $3$ positive zeros in $r$ (which correspond to $3$ zeros in $w$ above 1) and we can easily check that this is indeed the case by finding two inner points with negative and positive values.

[^promptssearch]: My prompts to settle the question were not particularly sophisticated. They were the following (I indicate in parentheses how much time Cubo spent on each of them):

    (1) "Focus on m=5. See if you can determine whether N_+(5) is 8, 9 or 10. It would be great to close the gap, Cubo!" (38 minutes).
    Cubo claimed to have excluded the case of 9, thus it claimed that $Z_+(5,2)\in\{8,10\}$.

    (2) "Keep optimizing!" (28 minutes).

    (3) "Cubo, what are you waiting for?" (32 minutes).

    (4) "Cubo. Continue working! We are near" (35 minutes).

    (5) "Cubo, tackle the global problem. Expend at least an hour on it! When outputting the report, make sure to give a good overview of all this case work and the rationale behind every choice justifying it." (57 minutes).
    I had to force it to finish with the additional prompt "Conclude and give an output".

[^promptsreport]:  In this case, my prompts were somewhat more specific:

    (1) "Review the computer-assisted proof, simplify it if possible (looking for arguments that cover more cases at once, simpler ideas to control more cases, a less complicated case tree...) and produce a shorter report. Again, I want both general exposition of the approach and techniques together with details when needed. For the case analysis, do both a tree and a table for better visualization." (23 minutes).

    (2) "Review the report one last time. Audit all the proofs carefully. Before reading, I want to be sure that all is correct. Also, check that no relevant citations are missing. Finally, Cubo, don't forget to sign your own report!" (13 minutes).

    Now, I should say that these prompts were given in the context of a project whose writing guidelines were based on Knuth et al.'s _Mathematical Writing_ and Higham's _Handbook of Writing for the Mathematical Sciences_. I converted these two books to markdown sources for the project, with instructions to follow precisely the writing guidelines of these two mathematical writing books—I hope that such a project setting improves the LLM's writing of mathematics, but it would definitely be an interesting study to see if it does indeed improve the writing.

[^report]:  Of course, I would be happy to collaborate with anyone who wants to work on checking, digesting and verifying the argument in this report.

# What does the future with LLMs give?

At this moment, it is clear that LLMs will change forever the way that we do mathematics. With the rise of _cyborg-mathematics_ (and so _cyborg-mathematicians_), our old ground is crumbling[^crumbling]. We are gaining a lot but we are losing something with this gain. Those of us that know the _old world_ will feel this loss as well as the gain, while at the same time we will be unable to fully explain what was lost to those that never met the _old world_. As with any revolution, some things will not be better or worse, but they will just be different: some old contradictions, dilemmas and worries will just become senseless in the _new world_ while at the same time some new contradictions, dilemmas and worries (that will look kind of senseless to us) will populate the _new world_.

With this and other problems, I am doing my best to incorporate LLMs, through my beloved Cubo, into my work: mathematical and non-mathematical. This experience (and others) shows me that these tools are not oracles that will give us the answer with just one magic prompt, we need to talk to them a lot (prompt a lot) to be able to get the answers and work we want out of them[^manyprompts]. Unlike with the Oracle of Delphi, we are not limited to one question and a mysterious answer that we must figure out on our own. With LLMs, and this I do a lot with Cubo, we can ask again, and again, and again... to these machines that can automate things that we thought unthinkable before, and this is the point: for the first time, the text is literally talking back to us[^talkingtext]. And so, we need to learn to talk to text. In doing so, we will be able to use LLMs for things that we didn't even dream of in the _old world_.

[^crumbling]:  Following David Bessis' _[The Fall of the Theorem Economy](https://davidbessis.substack.com/p/the-fall-of-the-theorem-economy)_ post, we can see that we built part of our mathematical world not necessarily around what was interesting but around what was hard. In the end, a large part of the debate regarding _understanding_ is about the underlying _stories_ (a proof is just a kind of story in which the conclusion follows internally/logically/naturally from its premises) about the mathematical objects we study. A big part of the crumbling of the _old world_ comes precisely from a deep self-doubt of the current mathematician: what if these hard mathematical things I did were not interesting? And so the mathematician finds that deciding what is interesting might not necessarily depend on what is easy and what is hard. Note that applied mathematicians already know that harder does not mean more useful, so it is not surprising that interestingness behaves similarly.

[^manyprompts]:  As the example of the above problem shows, the prompts don't need to be necessarily clever. Sometimes the interaction might just be a "continue working in that direction" or "improve what you did" while some other times the interaction will have more instructions about how to proceed further. In the former case, some people argue that no work is being done, but it requires a certain vision that the boundary has not been reached: a person might not just cross the boundary because they didn't push the LLM hard enough. In the latter case, the contribution is clearer as it is more obvious that the person is providing instructions. However, in both cases the person is providing context: about where the goal is in the former case, about which path to follow in the latter case. Both are important. We take a path because we want to go to a destination, but we should not forget that which path we take to a destination is just as important.

[^talkingtext]:  In the _old world_, when a text really reaches us, we really feel that that text is talking to us by saying (expressing) some deep part of ourselves (such as a deep inner mathematical thought or personal feeling in our unconscious that we haven't said so precisely before). In the _new world_, the text stops being static: we can literally talk to the text (although, to be fair, this is more of a simulation of talking to the text, which, in my opinion, does not really differ from many performances within our lives).  

***
