# Overview
The visualizer provides an interface where TMRs and Intermediate Results can be sent directly from the analyzer to the visualization without forcing the user to copy the results from a terminal or file and paste them into the text box. This is done by sending HTTP POST requests containing the desired TMR or results in a body field called "inputData". The POST requests should be sent to to /tmrData or /intermediateData for TMRs and intermediate results respectively. After the visualization server receives them they will appear when on the /listenTMR and /listenIntermediate pages which can be reached from the "Listen for analyzer TMRs" and "Listen for analyzer logs" buttons on the index page. These pages do not need to be refreshed as they will automatically update whenever the server receives data from the analyzer. 

# TMR Example
```
{inputData:"{'results': [{'TMR': {'HUMAN-1': {'HEIGHT': 0.8,
                                  'concept': 'HUMAN',
                                  'from-sense': 'JIM-N1',
                                  'is-in-subtree': 'OBJECT',
                                  'lex-source': 'NER',
                                  'sent-word-ind': (1, 0),
                                  'token': 'Jim'}},
              'concept_counts': {'HUMAN': {'count': 1, 'word-ind': [0]}},
              'words': {0: 'JIM-N1', 2: 'TALL-ADJ2'}}],
 'sent-num': 1,
 'sentence': 'Jim is tall.',
 'timestamp': '2016-Apr-28 12:17:26'}"}
```

# Intermediate Results Example
```
{inputData:"
 ===== SENTENCE 1 ,concept_base_number 1 =====
      Input Sentence = Jim is tall.
          SUBJECT :  2 tall, 0 Jim
              cop :  2 tall, 1 is
             ROOT : -1   , 2 tall
    Expected to SUCCEED


 ====> Processing dependency: [ SUBJECT , 2 tall , 0 Jim ]

 ====> Depenedency is replaced with: ['ADJ', 0, 2]

 Word = TALL is found in Lexicon, number of senses = 2

  -->> Head_sense= JIM-N1

    -->> Word_sense= TALL-ADJ2
      Successful match JIM-N1 and TALL-ADJ2

    -->> Word_sense= TALL-ADJ1
Input syn element MODS  not found in lex entry SYN-STRUC
     Skipping  TALL-ADJ1

--- Short Term Memory after processing the last dependency. Length= 1
{'dependency': '[SUBJECT, 2 tall, 0 Jim]',
 'results': [{'TMR': {'HUMAN-1': {'HEIGHT': 0.8,
                                  'concept': 'HUMAN',
                                  'from-sense': 'JIM-N1',
                                  'is-in-subtree': 'OBJECT',
                                  'lex-source': 'NER',
                                  'sent-word-ind': (1, 0),
                                  'token': 'Jim'}},
              'concept_counts': {'HUMAN': {'count': 1, 'word-ind': [0]}},
              'words': {0: 'JIM-N1', 2: 'TALL-ADJ2'}}],
 'timestamp': '2016-Apr-28 12:17:26'}
--- lex entries storage:
      word_index= 0 word_sense(s)= dict_keys(['JIM-N1'])
      word_index= 2 word_sense(s)= dict_keys(['TALL-ADJ2'])
-- Final result: Length= 1
{'results': [{'TMR': {'HUMAN-1': {'HEIGHT': 0.8,
                                  'concept': 'HUMAN',
                                  'from-sense': 'JIM-N1',
                                  'is-in-subtree': 'OBJECT',
                                  'lex-source': 'NER',
                                  'sent-word-ind': (1, 0),
                                  'token': 'Jim'}},
              'concept_counts': {'HUMAN': {'count': 1, 'word-ind': [0]}},
              'words': {0: 'JIM-N1', 2: 'TALL-ADJ2'}}],
 'sent-num': 1,
 'sentence': 'Jim is tall.',
 'timestamp': '2016-Apr-28 12:17:26'}
"}
```