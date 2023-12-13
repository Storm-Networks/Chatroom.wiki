This is a Four Fours answer key and discussion by Asher D. Klas. Currently, I list the whole number answers from 0 up to 1,000, available [here](https://docs.google.com/spreadsheets/d/1CcSB_gMDOXlPSaTNJG_mOIZPttjrp3jUw50T5PQqnHg/edit). Many other people have compiled lists including one up to 40,000. The goal of the four fours problem is to find a mathematical expression for every integer from 0 to some maximum positive integer, using only common mathematical symbols and exactly four fours (no other digits are allowed). For example, zero is 44-44, one is 44/44, 2 is 4/4+4/4, 3 is (4+4+4)/4, and so on. It turns out that there are many variations of the “four fours'' problem. One kind allows fewer fours, and prefers fewer fours; I’m not describing that version here. Since there are variations in what mathematical operations are allowed, I created an “impurity index” for each expression. Expressions with the lowest impurity are considered “better” than any expression with a higher impurity. Here are the impurity levels, along with the operations allowed at that level:


Impurity Index:

The “zeroth” level allows digit concatenation (e.g., “44”), addition (+), subtraction/negation (-), multiplication (*), division (/), square root (sqrt(...)), factorial (!), and power (^). Parentheses may be used for grouping. The digit 4 must be used exactly four times, and the decimal digit (.) can be used. 
This level isn’t used. Originally square roots and powers were here, but I later decided that they belonged with level zero.
The overline, an infinitely repeated digit. This is shown as a suffix ~ in ASCII text, so .4~ = 0.4444... = 4/9.
An arbitrary root power. In ASCII I write this as root(A,B) which means B^(1/A); therefore, root(.4,4) = 4**(1./0.4) = 32. 
The gamma function; gamma(x) = (x-1)! when x is a positive integer. More generally, gamma(z) = integral of 0 to infinity of t^(x-1)*e^(-t) dt.
 %, a suffix meaning “divide by 100”. So 4% = 0.04. I have only allowed this suffix after a constant number, so 4%, .4%, and .4~% are fine. However, I have NOT accepted it as a general “divide by 100” operation (as it is in spreadsheet functions), so expressions like sqrt(4)% are not used in the main list of answers. Also note that I would interpret (4/4)% as “1%”, not “100%” or “100”, even if I allowed that expression.
The square function. In ASCII this is square(...), so square(4) = 16. In the PDF I use sq(...) instead because of limited space.
logical-or (∨), exclusive-or (⊕), and logical-and (∧). In ASCII, exclusive-or is “xor”. I’m currently not actually using logical-or and logical-and, so that is more of a future idea than a current reality. These operators use the binary representations of their left and right sides, and compare the corresponding binary digits of their “input” number. In logical-or, the result is 1 if either input is 1 (else 0). In exclusive-or, the result is 1 if the inputs differ (else 0). In exclusive-or, the result is 1 if both inputs are 1 (else 0). Examples: Since 12 has the binary value of 1100, and 10 has the binary value 1010, we can compute the following: 12∨10 = 14 (binary 1110), 12⊕10 = 6 (binary 0110), and 12∧10 = 8 (binary 1000)
logical left shift (<<) and right shift (>>) these operators take the binary representation of the left-hand number, and shift those bits by the number of positions specified by the left hand number. When shifting to the right, the rightmost bits “disappear”; when shifting to the left, the rightmost bits being added are set to zero. Since these are primarily computer operations, and are arguably less common, I’ve assigned them the worst impurity.


There are many operations I’m intentionally excluding. I don’t include the “logical not” operator, because it would only make sense given a finite number of bits. I don’t include the trigonometric functions - some people use trigonometric functions in degrees, but the usual definition of these functions is radians. I don’t include operations such as “round”, “floor”, and “ceiling” - these are approximation operators and don’t seem appropriate. 
I don’t include the “log” operators, and for an interesting reason; there’s a way to use any log operator to create any number. Here’s the explanation from the “Four Fours Problem”, a compilation by Paul Bourke. He credits Ben Rudiak-Gould with this description of how natural logarithms (ln()) can be used to represent any positive integer n as:
n = -ln[ln(sqrt(sqrt(…(sqrt(4))…)))/ln(4)]/ln(4)
Where the number of nested sqrt() functions is twice n.
	There are other operators I have not considered at this time. This includes the greatest common denominator GCD(x,y), least common multiple LCM(x,y) the “mod” (modulo) function, and the Euler function ϕ(x). Functions for permutations and combinations could be added, too. However, no one else seems to be using those operations for the four fours problem, so I decided to not include them (at least at this time).
	It could be argued that I should prefer the “percent” operator (%) over the “gamma” operator (i.e. their impurity levels should be swapped). I preferred the Gamma operator because it seemed to me that the gamma operator was cleaner mathematically. I’ve sometimes wondered  if that’s really true, and perhaps someday I’ll change my mind. At least, it’s a debatable choice.
	For many numbers, there’s more than one way to represent the number; I always choose the solution with the smallest impurity, then the fewest number of operations within that impurity. For example, (4/4)^4/4 is another way to compute 1, but it requires 3 operations, and since 44/44 only requires one operation, I’ll use 44/44 instead. For this purpose, I counted percent and the over line as “operators”, and I don’t count parentheses as operators. Because I prefer solutions that have the fewest number of operations, some of the results shown are quite unusual. For example, most people would represent 16 as 4+4+4+4; this is valid, but the expression .4 • (44 - 4) only requires 2 operations instead of 3 so I’ll use that instead. I’m using the “usual” notation for these operations. I use a center-dot to represent multiplication, and I used “/“ to represent division so that less space will be used in representing all these numbers. Factorials are done before anything else, then powers, then multiplication and division, then addition and subtraction, then left and right shift, then logical and, then exclusive or, then logical or. Parentheses override this order, and the overline (e.g., .4̅) and percent sign are considered part of the number. I usually don’t parenthesize where it’s not necessary. For example, 4/.4/.4 has the value 25. Some people who have tried the four fours problem may still be surprised by some of the answers given here, because some of them use unusual mathematical expressions. For example, using 2 fours, you can represent the numbers 1 through 12:
(4 / 4)
(4 - (sqrt(4))
(sqrt(4 / .4̅)
(sqrt(4 * 4))
(sqrt(4) / .4)
(4! / 4)
(gamma(sqrt(4)) + gamma(4))
(4 + 4)
(4 / .4̅)
(4 / .4)
(sqrt(gamma(sqrt4)) + gamma(gamma(4)))
(4! / (sqrt(4)) 
My favorite with two fours is 32, which can be represented as (root(.4)4), using .4 as an arbitrary root. By starting with these building blocks, you can represent lots of numbers.
	Note that there’s no need to list negative numbers. Any value -x could be formed by finding the positive x and then changing the expression to -(x).

Some of these solutions, such as 113 and 123, are incredibly difficult to find. Here are my solutions for 113 and 123 (including their impurity levels):

  113 (4) = gamma(gamma(4))-(4!+4)/4
  123 (0) = sqrt(sqrt(sqrt((sqrt(4)/.4)^4!)))-sqrt(4)

Solutions from others

Some people have allowed me to use their solutions.

Geoffrey Caveney has created (almost) all gamma function solutions for 113, gamma(gamma(4))-gamma(4)-gamma(4/4). He also noted that since gamma(2)=1 there are several "almost all gamma" solutions for 113, at least (gamma(gamma(4))-gamma(4)-gamma(sqrt(4)))*gamma(sqrt(4)), (gamma(gamma(4))-gamma(4)-gamma(sqrt(4)))/gamma(sqrt(4)), and (gamma(gamma(4))-gamma(4)-gamma(sqrt(4)))^gamma(sqrt(4)).

A special thank-you goes to Colin Harkins, who has a great list!

I intend to fold them in eventually, but for now, additions from others (some of which use additional functions) are:
‘’’
93 (0) = (4 - sqrt(sqrt(sqrt(sqrt(4^ - 4!))))) * 4!   [Colin Harkins]
99 (0) = ((sqrt(sqrt(sqrt(sqrt(4))))^-4!)+4)*4!
         [XDCrown per [this](https://www.youtube.com/watch?v=Noo4lN-vSvw&t=122s&scrlybrkr=ccd19dce) using a negative exponent]
         He has another solution that interprets (4/4)% as "100", but I
         don't accept that approach and in any case I would interpret
         (4/4)% as 1% = 0.01, not as 100, even if I accepted it.
197 (5) = (4-(4!/4)%)/sqrt(4)%                 [Anthony Bailey, better than 6]
          HOWEVER: this uses "%" as a general "divide by 100" operation,
          which I have avoided in the main answers.
239 (0) = ((4!*4)-.4)/.4                       [Jay N. Giedd]
299 (0) = ((sqrt(4) / .4)! – .4) / .4   [Colin Harkins]
343 (0) = sqrt(sqrt(sqrt((sqrt(4) / .4 + sqrt(4))^4!)))   [Colin Harkins]
351 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))-4!        [Colin Harkins]
371 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))-4         [Colin Harkins]
373 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))-sqrt(4)   [Colin Harkins]
377 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))+sqrt(4)   [Colin Harkins]
379 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))+4         [Colin Harkins]
383 (2) = (4^4 - sqrt(.4~))/sqrt(.4~)   [Colin Harkins]
385 (2) = (4^4 + sqrt(.4~))/sqrt(.4~)   [Colin Harkins]
397 (5) = (4+4-gamma(4)%)/sqrt(4)%             [Anthony Bailey, better than 6]
          HOWEVER: this uses "%" as a general "divide by 100" operation,
          which I have avoided in the main answers.
399 (0) = 4!/sqrt(sqrt(sqrt(.4^ 4!)))+4!       [Colin Harkins]
427 (5) = sqrt(4) / .4~% - 4! + gamma(sqrt(4))   [Colin Harkins]
437 (2) = (sqrt(4) - 4%) / .4~% - 4   [Colin Harkins]
461 (5) = sqrt(4)/.4~%+sqrt(gamma(gamma(4))+gamma(sqrt(4))   [Colin Harkins]
462 (0) = (4! - sqrt(4))! / (4! - 4)!   [Colin Harkins]
495 (2) = (4! - sqrt(4)) / (.4~ - .4)   [Colin Harkins]
507 (4) = gamma(4!) / (gamma(4! – sqrt(4))) + gamma(sqrt(4))   [Colin Harkins]
519 (5) = gamma(4) - (gamma(sqrt(4) / .4~%) + 4!   [Colin Harkins]
525 (2) = (4! - sqrt(.4~)) / (.4~ - .4)   [Colin Harkins]
531 (2) = (4! - .4) / (.4~ - .4)   [Colin Harkins]
538 (2) = (4! / (.4~ - .4)) - sqrt(4)   [Colin Harkins]
542 (2) = (4! / (.4~ - .4)) + sqrt(4)   [Colin Harkins]
549 (2) = (4! + .4) / (.4~ - .4)   [Colin Harkins]
555 (2) = (4! + sqrt(.4~)) / (.4~ - .4)   [Colin Harkins]
563 (5) = ((gamma(sqrt(4)) / .4~%) + sqrt(4%)) / .4   [Colin Harkins]
573 (0) = (4! - sqrt(sqrt(sqrt(sqrt(4^-4!))))) * 4!   [Colin Harkins]
579 (0) = (4! + sqrt(sqrt(sqrt(sqrt(4^-4!)))))*4!   [Colin Harkins]
641 (0) = (4^4 + .4) / .4   [Colin Harkins]
789 (5) = ((4% + 4) / .4~%) - gamma(gamma(4))   [Colin Harkins]
797 (5) = ((gamma(gamma(4)) * .4~) - sqrt(4%)) / sqrt(.4~%)   [Colin Harkins]
803 (5) = ((gamma(gamma(4)) * .4~) + sqrt(4%)) / sqrt(.4~%)   [Colin Harkins]
853 (5) = (4 - sqrt(4%)) / .4~% - sqrt(4)   [Colin Harkins]
857 (5) = (4 - sqrt(4%)) / .4~% + sqrt(4)   [Colin Harkins]
859 (5) = (4 - sqrt(4%)) / .4~% + 4  [Colin Harkins]
863 (2) = (4! * 4! - sqrt(.4~)) / sqrt(.4~)   [Colin Harkins]
865 (2) = (4! * 4! + sqrt(.4~)) / sqrt(.4~)   [Colin Harkins]
877 (5) = 4 / .4~% - 4! + gamma(sqrt(4)   [Colin Harkins]
883 (5) = (4 - sqrt(.4~%)) / .4~% - sqrt(4)   [Colin Harkins]
889 (5) = (4 - sqrt(.4~%)) / .4~% + 4  [Colin Harkins]
892 (5) = 4 / .4~% - 4 - 4   [Colin Harkins]
893 (5) = 4 / .4~% - gamma(4) - gamma(sqrt(4))   [Colin Harkins]
907 (5) = (4% + 4) / .4~% - sqrt(4)   [Colin Harkins]
911 (5) = (4% + 4) / .4~% + sqrt(4)   [Colin Harkins]
913 (5) = (4% + 4) / .4~% + 4   [Colin Harkins]
914 (5) = (4 + sqrt(.4~%)) / .4~% - gamma(sqrt(4)   [Colin Harkins]
917 (5) = (4 + sqrt(.4~%)) / .4~% + sqrt(4)   [Colin Harkins]
919 (5) = (4 + sqrt(.4~%)) / .4~% + 4   [Colin Harkins]
921 (5) = (4 + sqrt(.4~%)) / .4~% + gamma(4)   [Colin Harkins]
922 (5) = (4 / .4~%) + 4! - sqrt(4)   [Colin Harkins]
923 (5) = (4 / .4~%) + 4! - gamma(sqrt(4))   [Colin Harkins]
926 (5) = (4 / .4~%) + 4! + sqrt(4)   [Colin Harkins]
933 (5) = (4% + 4) / .4~% + 4!   [Colin Harkins]
939 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! - gamma(4)   [Colin Harkins]
941 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! - 4   [Colin Harkins]
943 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! - sqrt(4)   [Colin Harkins]
947 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! + sqrt(4)   [Colin Harkins]
949 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! + 4   [Colin Harkins]
955 (5) = 4 / .4% - sqrt(4%) / .4~%   [Colin Harkins]
990 (2) = 44/(.4~-.4)  [Roger Webber]
951 (0) = 4!*(4!+sqrt(sqrt(sqrt(.4^(-4!)))))   [Roger Webber]
5417 = Φ(Φ(Φ(Φ(sq(sq(sq(4)))))))+ Γ(√ 4)+4!+sq(sq(Γ(4))) [Arsenic]
9573 = sq(gamma(4))/.4%+sq(4!)-pi(gamma(4)) [Arsenic]
29675 = gamma(gamma(4))/.4%-sq(pi(phi(phi(sq(sq(4)))))-gamma(sqrt(4)) [Arsenic]
29677 = gamma(gamma(4))/.4%-sq(pi(phi(phi(sq(sq(4)))))+gamma(sqrt(4)) [Arsenic]
‘’’

In the paper I mention some possible extensions; one possibility is using Euler's totient function phi(n). Geoffrey Caveney investigated using this phi() function and made a number of observations. First, he noted that no existing combination of functions and operations seems to be able to express 2179, 2227, 2263, 2467, 2611, etc., with four fours, while they can also be solved with phi. He shows that the phi function can express 2304 with just one four: gamma(4) = 6. He then showed some other useful values that can be derived with phi, including:

sq(gamma(4)) = 36
phi(sq(gamma(4))) = 12
sq(phi(sq(gamma(4)))) = 144
phi(sq(phi(sq(gamma(4))))) = 48
sq(phi(sq(phi(sq(gamma(4)))))) = 2304
phi(4!) = 8
phi(gamma(gamma(4))) = 32
sq(phi(4!)) = 64
phi(sq(sq(4))) = 128
phi(gamma(4)!) = 192
phi(sq(sq(gamma(4)))) = 432
In addition, he said that:
It is also important to note that because phi(2^n) = 2^(n-1), any power of 2 can be expressed with just one four, with the repeated application of the square function followed by the repeated application of the phi function. For example,
phi(phi(phi(phi(phi(phi(phi(sq(sq(sq(4)))))))))) = 512
phi(phi(phi(phi(phi(phi(sq(sq(sq(4))))))))) = 1024
phi(phi(phi(phi(phi(sq(sq(sq(4)))))))) = 2048

The expression for 2304 with one four in particular allows us to express the four smallest unsolved numbers with four fours:
2179 = sq(phi(sq(phi(sq(gamma(4))))))-gamma(gamma(4))-sqrt(4)/.4
2227 = sq(phi(sq(phi(sq(gamma(4))))))-phi(gamma(gamma(4)))-gamma(4)!/sq(4)
2263 = sq(phi(sq(phi(sq(gamma(4))))))-sq(gamma(4))-4-gamma(sqrt(4))
2467 = sq(phi(sq(phi(sq(gamma(4))))))+phi(sq(sq(4)))+sq(gamma(4))-gamma(sqrt(4))
The next unsolved number requires somewhat more extensive use of the phi function:
2611 = phi(phi(phi(phi(phi(sq(sq(sq(4))))))))+sq(4!)-phi(sq(gamma(4)))-gamma(sqrt(4))
In addition, here are solutions for some important non-integers (here non-real complex numbers are just fine as intermediate results); many were provided by others:

pi (0) = (sqrt(4)/4)!^sqrt(4)*4 [Colin Harkins]
    This exploits the fact that (1/2)! = sqrt(pi)/2, which only works
    if you accept non-integer factorials (per the gamma function).
tau [2*pi] (4) = gamma(sqrt(4)/4)^sqrt(4)*sqrt(4) [Colin Harkins]
Golden ratio (4) = gamma(sqrt(4)+(sqrt(4)/.4))/sqrt(4) [Colin Harkins]
    This is based on the golden ratio's algebraic representation (1+sqrt(5))/2.
i (0) = sqrt(4-4-4/4) [Colin Harkins]
    This one is easy, but it is listed for completeness.
    You can get -i by just inserting "-" at the beginning of the expression.
e (6) = root(square(gamma(sqrt(4)/4))*sqrt(-gamma(sqrt(4))),-gamma(sqrt(4)))
    [David A. Wheeler and Colin Harkins]
    This is tricky.  Since e^(pi*i)+1=0, then root(pi*i,-1) is e.
    To create the piece parts we can use gamma(.5)=sqrt(pi) and gamma(2)=1.
sqrt(2) (0) = sqrt(4/4+4/4) [David A. Wheeler]
There are many related problems, such as selecting four digits other than four fours, or allowing up to four digits. Geoffrey Caveney has identified many interesting properties from using the digits 1,2,3, and 4 exactly once each.

Related Lists

Other sites that discuss the four fours problem (or related problems) include the comp-sci collection, Paul Bourke’s collection (with Frank Mrazik) (but note that some solutions use non-standard notation!), the collection of “interesting” solutions at wheels.org, and the Math Forum/Ruth Carter’s list at Pete Karsanow’s Four Fours FAQ. Anthony Bailey has some answers with a similar but not identical notion of purity. There is also a page emphasizing solutions based on the book for Texas Instruments (TI) calculators (note: this site has download limitations and sometimes isn’t available). Mathnet discusses the Four Fours Problem too. Note that there are many variations in the rules (e.g., some allow fewer than four fours, or different operations). Heiner discusses a variant called the “year puzzle.”

A related paper is ”Single Digit Representations of Natural Numbers” by Inder J. Taneja

The first known occurrence of this puzzle in print is in “Mathematical Recreations and Essays” by W. W. Rouse Ball, published in 1892. Ball describes it as a “traditional recreation”.This is a Four Fours answer key and discussion by Asher D. Klas. Currently, I list the whole number answers from 0 up to 1,000, available [here](https://docs.google.com/spreadsheets/d/1CcSB_gMDOXlPSaTNJG_mOIZPttjrp3jUw50T5PQqnHg/edit). Many other people have compiled lists including one up to 40,000. The goal of the four fours problem is to find a mathematical expression for every integer from 0 to some maximum positive integer, using only common mathematical symbols and exactly four fours (no other digits are allowed). For example, zero is 44-44, one is 44/44, 2 is 4/4+4/4, 3 is (4+4+4)/4, and so on. It turns out that there are many variations of the “four fours'' problem. One kind allows fewer fours, and prefers fewer fours; I’m not describing that version here. Since there are variations in what mathematical operations are allowed, I created an “impurity index” for each expression. Expressions with the lowest impurity are considered “better” than any expression with a higher impurity. Here are the impurity levels, along with the operations allowed at that level:


Impurity Index:

The “zeroth” level allows digit concatenation (e.g., “44”), addition (+), subtraction/negation (-), multiplication (*), division (/), square root (sqrt(...)), factorial (!), and power (^). Parentheses may be used for grouping. The digit 4 must be used exactly four times, and the decimal digit (.) can be used. 
This level isn’t used. Originally square roots and powers were here, but I later decided that they belonged with level zero.
The overline, an infinitely repeated digit. This is shown as a suffix ~ in ASCII text, so .4~ = 0.4444... = 4/9.
An arbitrary root power. In ASCII I write this as root(A,B) which means B^(1/A); therefore, root(.4,4) = 4**(1./0.4) = 32. 
The gamma function; gamma(x) = (x-1)! when x is a positive integer. More generally, gamma(z) = integral of 0 to infinity of t^(x-1)*e^(-t) dt.
 %, a suffix meaning “divide by 100”. So 4% = 0.04. I have only allowed this suffix after a constant number, so 4%, .4%, and .4~% are fine. However, I have NOT accepted it as a general “divide by 100” operation (as it is in spreadsheet functions), so expressions like sqrt(4)% are not used in the main list of answers. Also note that I would interpret (4/4)% as “1%”, not “100%” or “100”, even if I allowed that expression.
The square function. In ASCII this is square(...), so square(4) = 16. In the PDF I use sq(...) instead because of limited space.
logical-or (∨), exclusive-or (⊕), and logical-and (∧). In ASCII, exclusive-or is “xor”. I’m currently not actually using logical-or and logical-and, so that is more of a future idea than a current reality. These operators use the binary representations of their left and right sides, and compare the corresponding binary digits of their “input” number. In logical-or, the result is 1 if either input is 1 (else 0). In exclusive-or, the result is 1 if the inputs differ (else 0). In exclusive-or, the result is 1 if both inputs are 1 (else 0). Examples: Since 12 has the binary value of 1100, and 10 has the binary value 1010, we can compute the following: 12∨10 = 14 (binary 1110), 12⊕10 = 6 (binary 0110), and 12∧10 = 8 (binary 1000)
logical left shift (<<) and right shift (>>) these operators take the binary representation of the left-hand number, and shift those bits by the number of positions specified by the left hand number. When shifting to the right, the rightmost bits “disappear”; when shifting to the left, the rightmost bits being added are set to zero. Since these are primarily computer operations, and are arguably less common, I’ve assigned them the worst impurity.


There are many operations I’m intentionally excluding. I don’t include the “logical not” operator, because it would only make sense given a finite number of bits. I don’t include the trigonometric functions - some people use trigonometric functions in degrees, but the usual definition of these functions is radians. I don’t include operations such as “round”, “floor”, and “ceiling” - these are approximation operators and don’t seem appropriate. 
I don’t include the “log” operators, and for an interesting reason; there’s a way to use any log operator to create any number. Here’s the explanation from the “Four Fours Problem”, a compilation by Paul Bourke. He credits Ben Rudiak-Gould with this description of how natural logarithms (ln()) can be used to represent any positive integer n as:
n = -ln[ln(sqrt(sqrt(…(sqrt(4))…)))/ln(4)]/ln(4)
Where the number of nested sqrt() functions is twice n.
	There are other operators I have not considered at this time. This includes the greatest common denominator GCD(x,y), least common multiple LCM(x,y) the “mod” (modulo) function, and the Euler function ϕ(x). Functions for permutations and combinations could be added, too. However, no one else seems to be using those operations for the four fours problem, so I decided to not include them (at least at this time).
	It could be argued that I should prefer the “percent” operator (%) over the “gamma” operator (i.e. their impurity levels should be swapped). I preferred the Gamma operator because it seemed to me that the gamma operator was cleaner mathematically. I’ve sometimes wondered  if that’s really true, and perhaps someday I’ll change my mind. At least, it’s a debatable choice.
	For many numbers, there’s more than one way to represent the number; I always choose the solution with the smallest impurity, then the fewest number of operations within that impurity. For example, (4/4)^4/4 is another way to compute 1, but it requires 3 operations, and since 44/44 only requires one operation, I’ll use 44/44 instead. For this purpose, I counted percent and the over line as “operators”, and I don’t count parentheses as operators. Because I prefer solutions that have the fewest number of operations, some of the results shown are quite unusual. For example, most people would represent 16 as 4+4+4+4; this is valid, but the expression .4 • (44 - 4) only requires 2 operations instead of 3 so I’ll use that instead. I’m using the “usual” notation for these operations. I use a center-dot to represent multiplication, and I used “/“ to represent division so that less space will be used in representing all these numbers. Factorials are done before anything else, then powers, then multiplication and division, then addition and subtraction, then left and right shift, then logical and, then exclusive or, then logical or. Parentheses override this order, and the overline (e.g., .4̅) and percent sign are considered part of the number. I usually don’t parenthesize where it’s not necessary. For example, 4/.4/.4 has the value 25. Some people who have tried the four fours problem may still be surprised by some of the answers given here, because some of them use unusual mathematical expressions. For example, using 2 fours, you can represent the numbers 1 through 12:
(4 / 4)
(4 - (sqrt(4))
(sqrt(4 / .4̅)
(sqrt(4 * 4))
(sqrt(4) / .4)
(4! / 4)
(gamma(sqrt(4)) + gamma(4))
(4 + 4)
(4 / .4̅)
(4 / .4)
(sqrt(gamma(sqrt4)) + gamma(gamma(4)))
(4! / (sqrt(4)) 
My favorite with two fours is 32, which can be represented as (root(.4)4), using .4 as an arbitrary root. By starting with these building blocks, you can represent lots of numbers.
	Note that there’s no need to list negative numbers. Any value -x could be formed by finding the positive x and then changing the expression to -(x).

Some of these solutions, such as 113 and 123, are incredibly difficult to find. Here are my solutions for 113 and 123 (including their impurity levels):

  113 (4) = gamma(gamma(4))-(4!+4)/4
  123 (0) = sqrt(sqrt(sqrt((sqrt(4)/.4)^4!)))-sqrt(4)

Solutions from others

Some people have allowed me to use their solutions.

Geoffrey Caveney has created (almost) all gamma function solutions for 113, gamma(gamma(4))-gamma(4)-gamma(4/4). He also noted that since gamma(2)=1 there are several "almost all gamma" solutions for 113, at least (gamma(gamma(4))-gamma(4)-gamma(sqrt(4)))*gamma(sqrt(4)), (gamma(gamma(4))-gamma(4)-gamma(sqrt(4)))/gamma(sqrt(4)), and (gamma(gamma(4))-gamma(4)-gamma(sqrt(4)))^gamma(sqrt(4)).

A special thank-you goes to Colin Harkins, who has a great list!

I intend to fold them in eventually, but for now, additions from others (some of which use additional functions) are:

93 (0) = (4 - sqrt(sqrt(sqrt(sqrt(4^ - 4!))))) * 4!   [Colin Harkins]
99 (0) = ((sqrt(sqrt(sqrt(sqrt(4))))^-4!)+4)*4!
         [XDCrown per [this](https://www.youtube.com/watch?v=Noo4lN-vSvw&t=122s&scrlybrkr=ccd19dce) using a negative exponent]
         He has another solution that interprets (4/4)% as "100", but I
         don't accept that approach and in any case I would interpret
         (4/4)% as 1% = 0.01, not as 100, even if I accepted it.
197 (5) = (4-(4!/4)%)/sqrt(4)%                 [Anthony Bailey, better than 6]
          HOWEVER: this uses "%" as a general "divide by 100" operation,
          which I have avoided in the main answers.
239 (0) = ((4!*4)-.4)/.4                       [Jay N. Giedd]
299 (0) = ((sqrt(4) / .4)! – .4) / .4   [Colin Harkins]
343 (0) = sqrt(sqrt(sqrt((sqrt(4) / .4 + sqrt(4))^4!)))   [Colin Harkins]
351 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))-4!        [Colin Harkins]
371 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))-4         [Colin Harkins]
373 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))-sqrt(4)   [Colin Harkins]
377 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))+sqrt(4)   [Colin Harkins]
379 (0) = 4!/sqrt(sqrt(sqrt(.4^4!)))+4         [Colin Harkins]
383 (2) = (4^4 - sqrt(.4~))/sqrt(.4~)   [Colin Harkins]
385 (2) = (4^4 + sqrt(.4~))/sqrt(.4~)   [Colin Harkins]
397 (5) = (4+4-gamma(4)%)/sqrt(4)%             [Anthony Bailey, better than 6]
          HOWEVER: this uses "%" as a general "divide by 100" operation,
          which I have avoided in the main answers.
399 (0) = 4!/sqrt(sqrt(sqrt(.4^ 4!)))+4!       [Colin Harkins]
427 (5) = sqrt(4) / .4~% - 4! + gamma(sqrt(4))   [Colin Harkins]
437 (2) = (sqrt(4) - 4%) / .4~% - 4   [Colin Harkins]
461 (5) = sqrt(4)/.4~%+sqrt(gamma(gamma(4))+gamma(sqrt(4))   [Colin Harkins]
462 (0) = (4! - sqrt(4))! / (4! - 4)!   [Colin Harkins]
495 (2) = (4! - sqrt(4)) / (.4~ - .4)   [Colin Harkins]
507 (4) = gamma(4!) / (gamma(4! – sqrt(4))) + gamma(sqrt(4))   [Colin Harkins]
519 (5) = gamma(4) - (gamma(sqrt(4) / .4~%) + 4!   [Colin Harkins]
525 (2) = (4! - sqrt(.4~)) / (.4~ - .4)   [Colin Harkins]
531 (2) = (4! - .4) / (.4~ - .4)   [Colin Harkins]
538 (2) = (4! / (.4~ - .4)) - sqrt(4)   [Colin Harkins]
542 (2) = (4! / (.4~ - .4)) + sqrt(4)   [Colin Harkins]
549 (2) = (4! + .4) / (.4~ - .4)   [Colin Harkins]
555 (2) = (4! + sqrt(.4~)) / (.4~ - .4)   [Colin Harkins]
563 (5) = ((gamma(sqrt(4)) / .4~%) + sqrt(4%)) / .4   [Colin Harkins]
573 (0) = (4! - sqrt(sqrt(sqrt(sqrt(4^-4!))))) * 4!   [Colin Harkins]
579 (0) = (4! + sqrt(sqrt(sqrt(sqrt(4^-4!)))))*4!   [Colin Harkins]
641 (0) = (4^4 + .4) / .4   [Colin Harkins]
789 (5) = ((4% + 4) / .4~%) - gamma(gamma(4))   [Colin Harkins]
797 (5) = ((gamma(gamma(4)) * .4~) - sqrt(4%)) / sqrt(.4~%)   [Colin Harkins]
803 (5) = ((gamma(gamma(4)) * .4~) + sqrt(4%)) / sqrt(.4~%)   [Colin Harkins]
853 (5) = (4 - sqrt(4%)) / .4~% - sqrt(4)   [Colin Harkins]
857 (5) = (4 - sqrt(4%)) / .4~% + sqrt(4)   [Colin Harkins]
859 (5) = (4 - sqrt(4%)) / .4~% + 4  [Colin Harkins]
863 (2) = (4! * 4! - sqrt(.4~)) / sqrt(.4~)   [Colin Harkins]
865 (2) = (4! * 4! + sqrt(.4~)) / sqrt(.4~)   [Colin Harkins]
877 (5) = 4 / .4~% - 4! + gamma(sqrt(4)   [Colin Harkins]
883 (5) = (4 - sqrt(.4~%)) / .4~% - sqrt(4)   [Colin Harkins]
889 (5) = (4 - sqrt(.4~%)) / .4~% + 4  [Colin Harkins]
892 (5) = 4 / .4~% - 4 - 4   [Colin Harkins]
893 (5) = 4 / .4~% - gamma(4) - gamma(sqrt(4))   [Colin Harkins]
907 (5) = (4% + 4) / .4~% - sqrt(4)   [Colin Harkins]
911 (5) = (4% + 4) / .4~% + sqrt(4)   [Colin Harkins]
913 (5) = (4% + 4) / .4~% + 4   [Colin Harkins]
914 (5) = (4 + sqrt(.4~%)) / .4~% - gamma(sqrt(4)   [Colin Harkins]
917 (5) = (4 + sqrt(.4~%)) / .4~% + sqrt(4)   [Colin Harkins]
919 (5) = (4 + sqrt(.4~%)) / .4~% + 4   [Colin Harkins]
921 (5) = (4 + sqrt(.4~%)) / .4~% + gamma(4)   [Colin Harkins]
922 (5) = (4 / .4~%) + 4! - sqrt(4)   [Colin Harkins]
923 (5) = (4 / .4~%) + 4! - gamma(sqrt(4))   [Colin Harkins]
926 (5) = (4 / .4~%) + 4! + sqrt(4)   [Colin Harkins]
933 (5) = (4% + 4) / .4~% + 4!   [Colin Harkins]
939 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! - gamma(4)   [Colin Harkins]
941 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! - 4   [Colin Harkins]
943 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! - sqrt(4)   [Colin Harkins]
947 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! + sqrt(4)   [Colin Harkins]
949 (5) = gamma(sqrt(4)) / .4~% + gamma(4)! + 4   [Colin Harkins]
955 (5) = 4 / .4% - sqrt(4%) / .4~%   [Colin Harkins]
990 (2) = 44/(.4~-.4)  [Roger Webber]
951 (0) = 4!*(4!+sqrt(sqrt(sqrt(.4^(-4!)))))   [Roger Webber]
5417 = Φ(Φ(Φ(Φ(sq(sq(sq(4)))))))+ Γ(√ 4)+4!+sq(sq(Γ(4))) [Arsenic]
9573 = sq(gamma(4))/.4%+sq(4!)-pi(gamma(4)) [Arsenic]
29675 = gamma(gamma(4))/.4%-sq(pi(phi(phi(sq(sq(4)))))-gamma(sqrt(4)) [Arsenic]
29677 = gamma(gamma(4))/.4%-sq(pi(phi(phi(sq(sq(4)))))+gamma(sqrt(4)) [Arsenic]

In the paper I mention some possible extensions; one possibility is using Euler's totient function phi(n). Geoffrey Caveney investigated using this phi() function and made a number of observations. First, he noted that no existing combination of functions and operations seems to be able to express 2179, 2227, 2263, 2467, 2611, etc., with four fours, while they can also be solved with phi. He shows that the phi function can express 2304 with just one four: gamma(4) = 6. He then showed some other useful values that can be derived with phi, including:

sq(gamma(4)) = 36
phi(sq(gamma(4))) = 12
sq(phi(sq(gamma(4)))) = 144
phi(sq(phi(sq(gamma(4))))) = 48
sq(phi(sq(phi(sq(gamma(4)))))) = 2304
phi(4!) = 8
phi(gamma(gamma(4))) = 32
sq(phi(4!)) = 64
phi(sq(sq(4))) = 128
phi(gamma(4)!) = 192
phi(sq(sq(gamma(4)))) = 432
In addition, he said that:
It is also important to note that because phi(2^n) = 2^(n-1), any power of 2 can be expressed with just one four, with the repeated application of the square function followed by the repeated application of the phi function. For example,
phi(phi(phi(phi(phi(phi(phi(sq(sq(sq(4)))))))))) = 512
phi(phi(phi(phi(phi(phi(sq(sq(sq(4))))))))) = 1024
phi(phi(phi(phi(phi(sq(sq(sq(4)))))))) = 2048

The expression for 2304 with one four in particular allows us to express the four smallest unsolved numbers with four fours:
2179 = sq(phi(sq(phi(sq(gamma(4))))))-gamma(gamma(4))-sqrt(4)/.4
2227 = sq(phi(sq(phi(sq(gamma(4))))))-phi(gamma(gamma(4)))-gamma(4)!/sq(4)
2263 = sq(phi(sq(phi(sq(gamma(4))))))-sq(gamma(4))-4-gamma(sqrt(4))
2467 = sq(phi(sq(phi(sq(gamma(4))))))+phi(sq(sq(4)))+sq(gamma(4))-gamma(sqrt(4))
The next unsolved number requires somewhat more extensive use of the phi function:
2611 = phi(phi(phi(phi(phi(sq(sq(sq(4))))))))+sq(4!)-phi(sq(gamma(4)))-gamma(sqrt(4))
In addition, here are solutions for some important non-integers (here non-real complex numbers are just fine as intermediate results); many were provided by others:

pi (0) = (sqrt(4)/4)!^sqrt(4)*4 [Colin Harkins]
    This exploits the fact that (1/2)! = sqrt(pi)/2, which only works
    if you accept non-integer factorials (per the gamma function).
tau [2*pi] (4) = gamma(sqrt(4)/4)^sqrt(4)*sqrt(4) [Colin Harkins]
Golden ratio (4) = gamma(sqrt(4)+(sqrt(4)/.4))/sqrt(4) [Colin Harkins]
    This is based on the golden ratio's algebraic representation (1+sqrt(5))/2.
i (0) = sqrt(4-4-4/4) [Colin Harkins]
    This one is easy, but it is listed for completeness.
    You can get -i by just inserting "-" at the beginning of the expression.
e (6) = root(square(gamma(sqrt(4)/4))*sqrt(-gamma(sqrt(4))),-gamma(sqrt(4)))
    [David A. Wheeler and Colin Harkins]
    This is tricky.  Since e^(pi*i)+1=0, then root(pi*i,-1) is e.
    To create the piece parts we can use gamma(.5)=sqrt(pi) and gamma(2)=1.
sqrt(2) (0) = sqrt(4/4+4/4) [David A. Wheeler]
There are many related problems, such as selecting four digits other than four fours, or allowing up to four digits. Geoffrey Caveney has identified many interesting properties from using the digits 1,2,3, and 4 exactly once each.

Related Lists

Other sites that discuss the four fours problem (or related problems) include the comp-sci collection, Paul Bourke’s collection (with Frank Mrazik) (but note that some solutions use non-standard notation!), the collection of “interesting” solutions at wheels.org, and the Math Forum/Ruth Carter’s list at Pete Karsanow’s Four Fours FAQ. Anthony Bailey has some answers with a similar but not identical notion of purity. There is also a page emphasizing solutions based on the book for Texas Instruments (TI) calculators (note: this site has download limitations and sometimes isn’t available). Mathnet discusses the Four Fours Problem too. Note that there are many variations in the rules (e.g., some allow fewer than four fours, or different operations). Heiner discusses a variant called the “year puzzle.”

A related paper is ”Single Digit Representations of Natural Numbers” by Inder J. Taneja

The first known occurrence of this puzzle in print is in “Mathematical Recreations and Essays” by W. W. Rouse Ball, published in 1892. Ball describes it as a “traditional recreation”.