---
layout: default
title: "Prolog Idioms"
description: My favorite prolog idioms
date: 2026-12-28
permalink: /posts/prolog-idioms/
math: true
---

# My favorite prolog idioms
*{{ page.date | date: "%B %-d, %Y" }}*

Prolog has a few mechanisms that make doing certain things distinct and
different in an interesting way. I'll list a few of them here.

## nth0

You can use `nth0/3` it to index into a list the way you'd probably expect:

```prolog
?- nth0(0, [a, b, c], Elem).
Elem = a.
```

You can also use it to find which index an element is at (!):

```prolog
?- nth0(I, [a, b, c], b).
I = 1 ;
```

This is already a cool and distinguishing thing about Prolog. You can use the
same "function" for both retrieval and search.

You can also use it to loop over all the elements!

```prolog
?- nth0(I, [a, b, c], Elem).
I = 0,
Elem = a ;
I = 1,
Elem = b ;
I = 2,
Elem = c.
```

## append

You can use `append/3` to append two lists together like you'd expect:

```prolog
?- append([a], [b, c], Result).
Result = [a, b, c].
```

You can also use it to cut the list at an index:

```prolog
?- length(Front, 1), append(Front, Back, [a, b, c]).
Front = [a],
Back = [b, c].
```

I find this very cool. You just describe what the first array (or second array)
looks like and it figures out the rest.

This also shows how seamless it is in Prolog to return multiple values. Since
there are no return values (there are just predicate arguments), the return
values are just additional arguments to the predicate.

You can even use it to loop over all possible cuts!

```prolog
?- append(Front, Back, [a, b, c]).
Front = [],
Back = [a, b, c] ;
Front = [a],
Back = [b, c] ;
Front = [a, b],
Back = [c] ;
Front = [a, b, c],
Back = [] ;
```

## equal

This is the coolest way I've found in any programming language to check if all
elements in a list are equal:

```prolog
?- maplist(=(_), [a, a, a]).
true.
```

You're basically creating a new variable and constraining it to be equal to all
the elements in the list and seeing if Prolog can satisfy that.

Check out <a href="/posts/equal/">this link</a> for a more detailed breakdown.
