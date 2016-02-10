OTHER BRANCH...
------------------------------

Then there is a branch where the *frightening* things Jan mentions were seen.

`git clone -b threading-heavily https://github.com/logicmoo/swipl-devel`

Which to see its diff... 

https://github.com/logicmoo/swipl-devel/compare/treading-lightly...logicmoo:treading-heavily#files_bucket

The branch happens in C with O_TERMSINK ( ~ 150 lines)

Initially I was going to try to use O_TERMSINK under the notion that it was needed to O_VERIFY_ATTRIBUTES request.    But only a very very small subset of O_TERMSINK  was needed to realize O_VERIFY_ATTRIBUTES.   And keeping them together I felt might make performance penalties too confusing.  (I've been expecting O_TERMSINK  to do more performance degradation than O_VERIFY_ATTRIBUTES )


I thank Jan for starting the critiques on O_TERMSINK. 

>  Putting pointers in global tables based on atoms
created from variable addresses make me worry a lot. It is very
expensive, has consequences for GC that I'd like to keep to the minimum
and seems dangerous. A GC changes the addresses and thus two things that
may seem different addresses may in fact be the same.

I removed that  .. It was such a bad idea!   I somehow mistakenly thought storing a value in the attributes would be slow.  Or I'd get in the way of code that did expect that extra attribute would have been put there.  But sanity prevails, and with your (Jan's) prodding I switched to storing it in an attribute.  In the scheme of things find_attribute() is not bad and currently I can't think of a better way to store the value.

> I also found the code below. I fear that can't be right. 

It wasn't , so now fixed/removed.

> A GC or shift will invalidate anything that is not held in a term_t handle.

I see, the reason for your  LD-> attvar.gc_attvars

> Notably I was seeking for a high-level description of the sinkmode stuff, so I can access the
costs and benefits. 

I am writing up the high-level now  @ https://docs.google.com/document/d/1jo8aG_C7wwh1lZzPsFMfh3DEcRjhTQ-MMT_D2_GimEQ/edit


OTHER BRANCH...
------------------------------
> Notably I was seeking for a high-level description of the sinkmode stuff, so I can access the
costs and benefits.

Minimum current costs offhand:  

* Code that prioritized  isVar before isAttVar might need isAttVar first Despite that attvars are the least likely thing ever on the stack. 
 * With a "X_on_unify_keep_vars" meaning "when unifying with a variable call $wakeup/1 using the variable instead of being put inside the other variable"
 * Once an attvat is seen: At least one if( TF)  {  ... }   per term comparison containing an attvar
* LD->slow_unify  will probably remain for more than just the debugger


Benefits:

Adding Paul Tarau's Fluents to SWI-Prolog.  

A Fluent is a prolog variable that has coroutines attached (and sometimes not).   What makes them different from attributed variables is that the Prolog's VM doesn't always need to provide these variables with backtracking or wakeups  ( or example EmptySinkFluent is a variable that is always free and never needs to be trailed yet two instances can be compared using == ).    Fluents can also be heavy: a text file can be a CharacterSourceFluent which is a variable that every time you REDO it moves to the next character in a file.  

Paul has many examples of what can be done with Fluents @  [http://www.cse.unt.edu/~tarau/research/99/fluents.html](http://www.cse.unt.edu/~tarau/research/99/fluents.html)  Some of the things listed there can already be done by SWI-Prolog.   Disclosure:  Douglas Miles i snot being seduced by "uniform interface for controlling multiple interpreters"  it seems interesting though!  And O_TERMSINK enables all of Paul's API documented.  But Douglas had developed this for a different end application,  it is so he and others he works for (but can't disclose)will stop feeling compelled to write yet another no gc crippled prolog in 2000 lines of C/C++ to enter into [CADE](http://www.cadeinc.org/) , [CASC](http://www.cs.miami.edu/~tptp/CASC/) and [IJCAR](http://www.ijcar.org/) or [ICAPS ](http://icaps16.icaps-conference.org/)  because of some idea they needed finer grained control of unification and backtracking and yet not interested in the rest of prolog.   And in doing some research discovered that coincidentally most of these those selective *cripplings* and *enhancements* of prolog ran parallel to having the identical controls required to produce BinProlog's Fluent model.  And still comes with the bonus API for those whom have a fetish for "uniform interface for controlling multiple interpreters".    Secretly, `verify_attributes/3` was implemented merely by converting all attvars to `fluent_sink/1`s  and then assigned in prolog's backdoor call to `'$attvar_assign'/2`)

Here is an example of a source_fluent presently in SWI-Prolog:

````
?- when(nonvar(_V),member(_V,[the(1),the(2),the(3)])), !, _V=the(X).
X=1;
X=2;
X=3
````

The cut in the above was just to remind us that the choicepoints are triggered in the unification.

O_TERMSINK would allow 

````
?- fluent_source(X), when(=(X,_),member(X,[1,2,3])), !, X=_.
X=1;
X=2;
X=3
````

An example of a sink_fluent presently in SWI-Prolog:

````
?- when(nonvar(V),
  (arg(1,V,C),flag(test,F,F+C),setarg(1,V,NewVar),
    when(nonvar(NewVar),
       (arg(1,V,C0),
        flag(test,F0,F0+C0),setarg(1,V,NewVarTwo))),
    when(nonvar(NewVarTwo),
       (arg(1,V,C1),
        flag(test,F1,F1+C1),setarg(1,V,_))))),
    V=the(1),V=the(2),V=the(3).
V = the(2),
C = F0, F0 = 1,
F = 0,
NewVar = C0, C0 = 2,
NewVarTwo = C1, C1 = F1, F1 = 3.

?- flag(test,W,W).

W = 6.
````

O_TERMSINK allows

````
?-fluent_sink(X),fluent_source(X),
    when(=(X,_),nonvar(X)->flag(test,F,F+X);flag(test,X,X)),X=1,X=2,X=3.
X=6
````

#### Fluent Constructors

**fluent_sink(-Sink).**

> #define X_no_bind 1 /* This tells C, even when asked to, to not bind the variable */

**fluent_source(-Source)**

>  #define X_on_unify_keep_vars 6 /* when unifying with a variable call $wakeup/1 using the variable instead of being put inside the other variable (our verify_attributes or a better hook may, in this case, label that other var) */

All composers start out decending for one or both constructors

#### Fluent Composers

*Fluent composers* provide abstract operations on `Fluents`. They are implemented with lazy semantics.  

`append_sources/3` creates a new `Source` with a `=/2` operation such that when the first `Source` is stopped, iteration continues over the elements of the second `Source`.

`compose_sources/3` provides a cartesian product style composition, the new `=/2` operation returning pairs of elements of the first and second `Source`.

`reverse_source/2` builds a new Source such that its `=/2` method returns its elements in reverse order.

`split_source/3` creates two `Source` objects identical to the `Source` given as first argument. It allows writing programs which iterate over a given `Source` multiple times.

`Sources` and `Sinks` may be related through a `discharge(+Source,+Sink)` operation which sends all the elements of the `Source` to the given `Sink`.

#### Fluent modifiers

To dynamically changing some attributes of a give Fluent. 

**For optimizations**

BinProlog's `set_persistent(Fluent,YesNo)` or SWI-Prolog's `attvar_override(Fluent, (+/-)no_trail)` thus
````
set_persistent(Var,YesNo):- 
  YesNo=yes ->  
    attvar_override(Var,+no_trail) ; 
    attvar_override(Var,-no_trail) .

````
> #define X_no_trail 2 /* Do not bother to trail the attvars previous value */

`attvar_override(Fluent, +no_wakeup)`

> #define X_no_wakeup 3 /* This tells C, it can skip calling $wakup/1  */

````
dont_care(Fluent):-attvar_override(Fluent, +no_wakeup+no_trail+no_bind).
````

**For brevity**

`attvar_override(Fluent, +peer_wakeup)`

>  #define X_peer_wakeup 5 /* schedule wakeup on other attvar's peers we unify with */

`attvar_override(Fluent, +peer_trail)`

>  #define X_peer_trail 4 /* Trail any assignment we are about to make on other variables */

`attvar_override(Fluent, +peer_trail)`

>  #define X_on_unify_replace 7 /* unify does not replace the attvar.. but the other way around */

#### Development modifiers

Used like:  `attvar_override(Fluent,+no_vmi)` or `attvar_default(_,+no_vmi)`

/* per var overloaded */
> #define X_disabled 0 /* Usually for enable the interp to run recursively not calling $wakeup (implies no_inherit) so that C may do our assignments instead of $wakeup */
#define X_no_inherit 8 /* this term sink doesn't not inherit flags */
#define X_uses_eager 9 /* this variable would like a chance to implement term comparison operators itself */ 
#define X_debug_attvars 10 /* print extra debug for ourselves */
#define X_debug_extreme  11 /* print extra debug for ourselves */
#define X_no_vmi 29 /* direct LD->slow_unify to be true for us to work */
#define X_vmi_ok 30 /* direct LD->slow_unify is optional */

#### Finer control term comparisons

attvar_default(`equal`,`eager`).  /* to make  ==/2 trigger a call to 
` eager_lr(equal,AttVar,Value)`  or  `eager_rl(equal,AttVar,Value) ` */

> #define WHEN_per_var_eager 0
#define WHEN_eager 0
#define WHEN_normal 1
#define WHEN_override 1
#define WHAT_unify 0 /*  eager(=) */
#define WHAT_equal 1 /*  eager(==) call can_unify for isomorphic testing on specialAttibutedVars */

> #define WHAT_variant 2 /*  eager(=@=) */
#define WHAT_unifiable 3 /*  eager(unifiable) */
#define WHAT_assignment 4 /* prioritize assignment  */
#define WHAT_copy_term 5 /*  eager(copy_term) */
#define WHAT_compare 6 /*  eager(compare) */
#define WHAT_bind_const 7
#define WHAT_unify_vp 8 /* unify_vp*/
#define WHAT_bind_vp 9 /* bind_vp*/

I  get it now,  `verify_attributes/3`  and  `attr_unify_hook/2`  can get exposed to a potential cyclic terms and may not be ready for it.   In which case cycle checking should be before and not after.   Since the consequence was:

````
?- set_prolog_flag(occurs_check,error).
true.

?- asserta((test:verify_attributes(Var,Value,[]):-writeln((test:verify_attributes(Var,Value))))).
true.

?- asserta((test:attr_unify_hook(Attr,Value):-writeln((test:attr_unify_hook(Attr,Value))))).
true.

?- put_attr(A,test,a), foo(A)=foo(ax(A,A)).
test:verify_attributes(_G18612,ax(_G18612,_G18612))
@(test:attr_unify_hook(a,S_1),[S_1=ax(S_1,S_1)])
ERROR: =/2: Cannot unify _G18759 with ax(_G18759,_G18759): would create an infinite tree

?- put_attr(A,test,a), foo(A,X)=foo(X,ax(A,A)).
test:verify_attributes(_G1078,ax(_G1078,_G1078))
@(test:attr_unify_hook(a,S_1),[S_1=ax(S_1,S_1)])
ERROR: =/2: Cannot unify _G1246 with ax(_G1246,_G1246): would create an infinite tree

?- put_attr(A,test,a), foo(A,Y)=foo(X,ax(A,A)),X=Y.
ERROR: =/2: Cannot unify _G2392 with ax(_G2392,_G2392): would create an infinite tree

````

And here is a test to watch for..

````
?- set_prolog_flag(occurs_check,true).
true.

?- put_attr(A,test,a), foo(A,X)=foo(X,ax(A,A)).
test:verify_attributes(_G4340,ax(_G4340,_G4340))
@(test:attr_unify_hook(a,S_1),[S_1=ax(S_1,S_1)])
A = X, X = ax(X, X) .
````

Hopefully this note does not distract too much... 

When implementing the C support for Paul Tarau's  (TermsSink/TermSource) Fluents  I had scenarios I replaced one end of unify with a copy_term of the Var .. and then  ran wakeup/1 on that Copy thus leaving the original Var free to move on.   I know that sounds almost obscene and unsupportable .. However  it worked out just fine and as long as I was thinking the goal was to deal with foreign (non prolog datatypes) such as xpce refs,  or pattern matchers,   .. the attributed variable is willing to do a "check" on anything it unifies to letting "it decide" the ways in which it was to be manipulated.  It may internally change its resulting value and even change the other sides values (not forced into the other side's of unifications expectations)

For example, we want the below to be true:

````
?-  freeze(Foo,setarg(1,Foo,cant)),  Foo=break_me(borken), Foo==break_me(cant).
Foo = break_me(cant).
````

This is a different piece of code but it shows the same heresy! 

````
%% subsumer_var(-X) is det.
%
%  Each time it is bound, it potentially becomes less bound!
%
%
% subsumer_var(X):- termsource(X),init_accumulate(X,subsumer_var,term_subsumer).
%
% ==
%  ?-  subsumer_var(X), X= a(1), X = a(2).
%  X = a(_)  ;
% false.
%
%  ?-  subsumer_var(X), X= a(1), X = a(2),  X=a(Y).
% X = a(Y).
% Y = _G06689  ;
% false.
%
%  ?-  subsumer_var(X), X= a(1), X = a(2),  X=b(1).
% false
% ==
%

subsumer_var(X):- mvar_set(X,+remainVar),init_accumulate(X,pattern,term_subsumer).

init_accumulate(Var,M,P):-put_attr(Var,accume,init_accumulate(Var,M,P)).

accume:verify_attributes(Var,Value,[]):- get_attr(Var,accume,Attr),accum_hook(Attr,Value).

% we have our first value!
accum_hook(init_accumulate(Var,M,P),Value):- nonvar(Value),!,put_attr(Var,accume,accume_value(Var,M,P,Value)).
% some other attribute module is trolling us (make no internal changes)
accum_hook(init_accumulate(_,_,_),Value):- !,var(Value).
% we have our subsumer job 
accum_hook(accume_value(Var,M,P,Prev),Value):- nonvar(Value),!,call(P, Prev,Value,Combined),nonvar(Combined),put_attr(Var,accume,accume_value(Var,M,P,Combined)).
% Someone passed a variable and we are a "termsource" (this is the signal to drain the bilge)
accum_hook(accume_value(_Var,_M,P,Prev),Value):-  var(Value),!, nonvar(P), wno_hooks(Prev=Value).
````


And it is even OK to have variables that are (in themselves)  able to turn unification with '='/2 into a choice point factory.
````
?- when(nonvar(X),member(X,[a(1),a(2),a(3)])), !, X=a(_).
X = a(1) ;
X = a(2) ;
X = a(3).
````


