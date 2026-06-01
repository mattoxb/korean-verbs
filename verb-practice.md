# Verb Practice Site

We need a web site similar to this vocab one to allow students to practice conjugating Korean
verbs to present tense.  The conjugations proceed differently based on the verb stem ending.

Here are the different stem types.  We may want to change these names.  We will use a manifest
file to provide these names.
- ㅗ/ㅏ + 아요
- other + 어요
- - ㄷ받침 -> ㄹ
- ㅂ받침  -> 우
- ㅣ+ 어요 -> 여요
- noun+하다 -> noun + 해요
- stem ㅡ+ 어요 -> 어요
- stem ends in 르 


## Workflow

User starts the web site.
For each of the categories above, there are three checkboxes.
- Need to learn vocab
- Need to practice endings
- Put in final quiz (This should auto select if the user picks ending practice)

For example:

  Verb Set                  Vocab Practice?   Ending Practice?   Final Quiz
- ㅗ/ㅏ + 아요                      y            y             
- other + 어요                      y            y             
- - ㄷ받침 -> ㄹ                                 y             
- ㅂ받침  -> 우                                  y              
- ㅣ+ 어요 -> 여요                  y                            
- noun+하다 -> noun + 해요          y                             
- stem ㅡ+ 어요 -> 어요                                            y
- stem ends in 르                                                  y


Then the user starts the quizzes.

## Vocab Quiz

For all the verbs that were selected "vocab", the computer combines them all into one
set where they pracice infinitive form and English (both ways possible) as we do in the current
vocab program.  They can select how many times they need to get it right.

## Conjugation Learning Quiz

For the ending practices, the user is given the infinitive and made to type in the present
tense conjugation.  This should happen "by set"; only one set should be presented and mastered at a time.
Once one set is mastered, we will proceed to the next set the user has selected.

The purpose is to give the user practice with the particular form.
It only goes from infinitive to present tense.

## Final Quiz (Select version)

After all the practices are done, all the verbs are mixed together and presented as a final quiz.
The user will be presented the infinitive and a set of four possible conjugations, only one is
correct.  The file format for this quiz will be

infinitive,correct,bad 1, bad 2, bad 3

The bad answers are incorrectly conjucated to present tense in a way that a beginner might do as a mistake.

## Final Quiz (Type version)

This will be the infitinves, but now the user has to type in the correct conjugations.


The user can pick which version of the final quiz they want to do, and can also pick "both" in which case
they do the selection first then the one or both kinds of final quizzes to do.


