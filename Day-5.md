# Day 5 (11/14)

***

## Regular Sets
For the first 30 minutes, I learned about Regular Sets. This included their properties, which is a law/set of laws that tells us about doing operations with regular sets. This set says that the result of a union, intersection, complement, difference, reversal, closure, or concatenation of regular sets will always be another regular set. I also learned about Finite State Automata (FSA). Their mathematical representation is listed in the notes below. I then learned how regular expressions (regex), regular sets, and finite state automata relate to one another. First, FSA are the theoretical foundation of computational work, and regex is a way of describing them. Any regex can be implemented as FSA, and any FSA can be described using regex (there's a typo in the notes there). Regex is a way to characterize a kind of language called regular language; thus, regular language can be described with the help of both FSA and regex. Finally, regular grammar is another way to characterize regular language. This topic took a decent amount of time due to the plethora of terms I had not heard before. Notes for this topic:
> ![Regular Sets (Day 4_)](https://user-images.githubusercontent.com/112722836/202919381-7e5594d6-1aa3-49bf-8f4c-3a4210429c6c.png)

## Career Research
Between the two sections, I did go on a bit of a related side tangent. I looked up more information on what a computational linguist might do, how much education is needed, etc. I learned that the overall job of a computational linguist is to develop computer software that deals with human (natural) language. This might include working on things like virtual assistants, data processing, and processing human input. I also learned that to be competitive in the field, one usually needs a master's or doctoral degree, or a bachelor's degree combined with work experience dealing with natural language software in a commercial environment. The websites I used are:
* [How to Become a Computational Linguist](https://www.wgu.edu/career-guide/information-technology/computational-linguist-career.html#:~:text=A%20computational%20linguist%20researches%2C%20creates,commands%20to%20a%20greater%20degree.)
* [What is a Computational Linguist? | Career Path and Overview](https://www.zippia.com/computational-linguist-jobs/)
* [Careers: Computational Linguistics - College of Liberal Arts](https://cla.csulb.edu/departments/linguistics/careers-computational-linguistics/)

## Regular Expressions (regex)
I spent the next 25 minutes taking notes on the purpose, properties, and symbols of regular expressions in order to learn more in depth about them. I learned that they are used to specify text strings, match or find other strings or sets of strings using specialized syntax, and search texts in UNIX and MS Word. Search engines use a variety of regex features. American mathematician Stephen Cole Kleene formalized the regex language. Its properties include that it is an algebraic notation, and that its use requires two things: the pattern one wants to search, and the corpus that is being searched. Its symbols are:
* lowercase epsilon, which indicates an empty string
* phi, which denotes an empty language
If X and Y are regex, then:
* X, Y
* X.Y (concatenation of X and Y)
* X + Y (union of X and Y)
* X*, Y* (Kleene closure of X and Y)
are all also regex.
This section also took a decent amount of time due to extra research on the operations listed. Notes for this section:
> ![Regex (Day 4_)](https://user-images.githubusercontent.com/112722836/202923760-669c0699-0d1c-4479-a16e-c91246dc559f.png)
