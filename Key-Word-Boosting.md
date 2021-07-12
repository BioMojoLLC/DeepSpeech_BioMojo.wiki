# Approach
// TODO 
# Process
## Boost Script
//TODO
## Make a new file
Run the script with specified key word and boosting value
```bash
boost.py -v vocab-500000.txt -o out.txt -w word_to_boost -b boost_value
```

## Append the files
```bash
gzip out.txt
zcat out.txt.gz librispeech-lm-norm.txt.gz > new_sentences.txt
gzip new_sentences.txt
```