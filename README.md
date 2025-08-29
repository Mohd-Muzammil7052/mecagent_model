## Problem I faced ---

First of all, since I have a laptop with a GPU but my setup was for Python 3.10, I initially tried to align CUDA + GPU with Python >= 3.11. However, I kept encountering errors — it always showed "DLL load failed." I tried everything: upgrading setuptools and wheel, reinstalling Microsoft Visual C++, but nothing worked.
So, I decided to use Colab. I transferred the required files from my PC to Colab and implemented an encoder-decoder model:
* Tokenizer: Creates a tokenizer for CAD code (cadquery), keeping the top 10k tokens.
* Sequence Length: Set to 64.
* Encode Function: Converts CAD code into integer token sequences and pads/truncates to a fixed length (64).
* Preprocessing: Resizes images to (224, 224), normalizes to (0,1), encodes code into tokens, and creates (input sequence, target sequence) for training.
* Encoder: I initially tried ResNet, but it was extremely slow (kidding — it took a lot of time). So, I switched to MobileNetV2 pretrained on ImageNet, which extracts a 128-D feature vector from images.
* Decoder: Embedding + sequence model. I initially used LSTM, but it was computationally heavy, causing GPU crashes, so I switched to GRU. It uses image features + sequence tokens to predict the next token.
* Training: Reshapes labels for training. Trained for 2 epochs (I know this is very low, but each epoch took a lot of time even after optimizations).
* Evaluation: At evaluation time, the model failed and always returned OOV (out-of-vocabulary) tokens. I tried to fix it, but it didn’t work. 😫

## What I learned 

* Getting things done in time is better than overcomplicating things or focusing on perfection.
* Avoiding making things unnecessarily complicated.

## What enhancements I performed

* Switched to MobileNetV2 instead of ResNet.
* Used GRUs instead of LSTMs.

## If given more time 

* I will run model again for more epochs, using dropouts, early stoppings and do hyper-parameter tuning too.

Last but not the least, I tried for straight 7 hrs but it didn't worked out as I thought but this gave me lot of teachings about solving a problem under pressure. Thank you for the opportunity. 😊
