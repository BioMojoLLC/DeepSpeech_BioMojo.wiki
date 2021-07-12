# Approach
// TODO 
# Process
## Boost Script
//TODO
## Make a new file
Run the script with specified key word and boosting value
```bash
boost.py -v path/to/vocabfile -o /path/to/outputfile -w word_to_boost -b boost_value
```

## Append the files
```bash
zcat out.txt librispeech-lm-norm.txt.gz > new_sentences.txt
gzip new_sentences.txt
```