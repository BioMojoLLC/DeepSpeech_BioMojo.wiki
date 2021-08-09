# Overview
This page runs through how to make a custom scorer. For this page, make sure you have backed out into the ```/workspace``` directory **before every bash section** provided.<br>
[Official DeepSpeech Documentation for the scorer](https://mozilla.github.io/deepspeech-playbook/SCORER.html)
## 1. Setting Up Kenlm
DeepSpeech has a version of kenlm included with it, however it does not have all of the functionality we need. This will install the full build of kenlm<br>
First, ```cd``` into /workspace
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
## 2. Getting Language Model Training Text
First, ```cd``` into /workspace
```bash
cd DeepSpeech/data/lm/
wget http://www.openslr.org/resources/11/librispeech-lm-norm.txt.gz
```
## 3. Generating Language Model
First, ```cd``` into /workspace
```bash
cd DeepSpeech/data/lm
python3 generate_lm.py --input_txt librispeech-lm-norm.txt.gz --output_dir . --top_k 500000 --kenlm_bins ../../../kenlm/build/bin/ --arpa_order 5 --max_arpa_memory "85%" --arpa_prune "0|0|1" --binary_a_bits 255 --binary_q_bits 8 --binary_type trie
```
You may run into an issue using generate_lm.py with custom .txt or .txt.gz files. For me the error was `TypeError: 'module' object is not callable`. The solution that worked for me was to install progressbar2 with
```bash
pip3 install progressbar2
```
## 4. Finding Optimal alpha and beta
First, ```cd``` into /workspace
```bash
cd DeepSpeech
python3 lm_optimizer.py --test_files data/bm_test/general-test.csv --checkpoint_dir fine_tuning_checkpoints --n_hidden 2048 --n_trials 6
```
## 5. Generating Scorer Package
First, ```cd``` into /workspace
```bash
cd DeepSpeech/data/lm
curl -LO https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/native_client.amd64.cuda.linux.tar.xz
tar xvf native_client.*.tar.xz
rm native_client.amd64.cuda.linux.tar.xz
```
Replace [alpha] and [beta] with the alpha and beta values you found in step 4.
```bash
./generate_scorer_package --alphabet ../alphabet.txt --lm lm.binary --vocab vocab-500000.txt   --package kenlm.scorer --default_alpha [alpha] --default_beta [beta]
```
This will create a scorer package called kenlm.scorer in /workspace/DeepSpeech/data/lm
## 6. Using Scorer
First, ```cd``` into /workspace
```bash
cd DeepSpeech
deepspeech --model path/to/model.pbmm --scorer data/lm/kenlm.scorer --audio path/to/audio_file.wav
```