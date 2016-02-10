I examined ECLiPSe's meta_attribute/2 .  Turns out I had already implemented quite a bit of it a couple months ago.   A couple notes from other issues https://github.com/SWI-Prolog/roadmap/issues/14#issuecomment-166110690

And the bottem 1/2 of https://github.com/SWI-Prolog/roadmap/issues/14#issuecomment-167494672

> #define WHAT_copy_term 5 / eager(copy_term) 
#define WHAT_compare 6 / eager(compare) 

I was kind of worried it was going to be hard to sell particularly those two features to the team..   

Luckily, I found documentation to explain my features!  http://eclipseclp.org/doc/userman/umsroot100.html#metahandlers

I know all of this can be done with term_expansions and rewrites.  (this doesn't relate to Jan's comments about term_expansions)    I am just noting matter how weird or complex we want to get we can surely do it with term/goal expansions alone! )  Here is the most commonly known examples of such 

````
:- constraints leq/2.
reflexivity  @ leq(X,X) <=> true.
antisymmetry @ leq(X,Y), leq(Y,X) <=> X = Y.
idempotence  @ leq(X,Y) \ leq(X,Y) <=> true.
transitivity @ leq(X,Y), leq(Y,Z) ==> leq(X,Z).
````

Now click here to see the term expansion https://dtai.cs.kuleuven.be/CHR/CHRrp/leq_optimised.pl
(The punchline is "Hard to tell the difference between madness and genius" ) 

I remembered a couple prolog impls I had studied  about 12 years ago thinking I could have done that in X number of lines from the impl itself easily.  (examples Jinni-Prolog, PAIP-Prolog, LarKC, KernelProlog ) I was unsure how easy it'd be in SWI's C.  I assumed it wouldn't be.   Although I knew SWI's foreign interface in my sleep I had no idea how many places unification was hidden and where wam would throw wrenches in my designs .  Turns out the places with unification is "hidden" is between 3-10 (not 166 places like i was afraid of)  (though technically in code is much higher i lump those still into the 3-10 since the pinching off points are easily reworkable from it's existing macros.. though thankfully they do not need reworked).  How many hidden copy_terms?  How many hidden assignments?   Still those numbers are reduced by the fact there are lots of macros.  EVEN, All these numbers combined are a fraction  of the number of the term_expansion meta hackeries required to make Constraint problems work.  

Anyways the beginnings of this is  started at 

https://github.com/logicmoo/swipl-devel/tree/eclipse_c/

I decided that I can write Tarau's fluents systems completely with ECLiPSe's meta_attribute/2 combined verify_attributes/2 (Which allows a variable to remain a variable even after binding with an atom )




