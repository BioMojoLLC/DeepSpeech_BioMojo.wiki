## 1. Setting Up Kenlm
DeepSpeech has a version of kenlm included with it, however it does not have all of the functionality we need. This will install the full build of kenlm.<br>
First, cd into /workspace
```bash
git clone https://github.com/kpu/kenlm
cd kenlm
mkdir -p build
apt update
apt install -y cmake
apt install build-essential libboost-system-dev libboost-thread-dev libboost-program-options-dev libboost-test-dev libeigen3-dev zlib1g-dev libbz2-dev liblzma-dev
cd build
cmake ..
make -j 4
```
## 2. Getting Text Document
First, cd into /workspace
```bash
apt install wget
cd DeepSpeech/data/lm/
wget http://www.openslr.org/resources/11/librispeech-lm-norm.txt.gz
```
## 3. Using taskcluster.py to Set Up the Scorer Generation Files
First, cd into /workspace
```bash
cd DeepSpeech
python3 util/taskcluster.py --target .
```
## 4. Generating Vocab list
First, cd into /workspace
```bash
pip3 install progressbar
cd DeepSpeech/data/lm
python3 generate_lm.py --input_txt librispeech-lm-norm.txt.gz --output_dir . \
  --top_k 500000 --kenlm_bins ../../../kenlm/build/bin/ \
  --arpa_order 5 --max_arpa_memory "85%" --arpa_prune "0|0|1" \
  --binary_a_bits 255 --binary_q_bits 8 --binary_type trie
```
## 5. Generating Scorer Package
First, cd into /workspace
```bash
cd DeepSpeech
./generate_scorer_package --alphabet data/alphabet.txt --lm data/lm/lm.binary --vocab data/lm/vocab-500000.txt \
  --package kenlm.scorer --default_alpha 0.931289039105002 --default_beta 1.1834137581510284
```