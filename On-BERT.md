**Bidirectional Encoder Representations from Transformers**

#### BERT Family 
[Source](https://www.deepset.ai/blog/the-definitive-guide-to-bertmodels)

**RoBERTa**: Improved version of BERT with dynamic MLM (Masked Language Modeling). <br />
**PolyglottalBERT**: Multilingual BERTs. <br />
**BioBERT**: Model retrained on a biomedical corpus. <br />
**SciBERT**: A model trained on over one million published articles. <br />
**BERTweet**: a RoBERT model trained on 850 million tweets. <br />
**FinBERT**: Model trained on financial domain. <br /><br />

**BERT model distillation:**
Current research in BERT is using large, performant models to direct the training of smaller and more efficient models. <br />
The smaller, distilled model learns to imitate most of the larger model's learning knowledge, which the smaller models would not have the bandwidth to acquire during their own training.

#### Inner working of BERT 
[Source](https://gmihaila.medium.com/%EF%B8%8F-bert-inner-workings-1c3054cd1591)

InputEmbedding = TokenEmbedding + SegmentEmbedding + PositionEmbedding <br /><br />
TokenEmbedding: WordPiece embeddings<br />
SegmentEmbedding: To distinguish sentence A from sentence B (used in Next Sentence Prediction)<br />
PositionEmbedding: To encode token position, since transformers have no recurrence.<br /><br />

#### Components
Layers: 12 <br />
Hidden size: 768 <br />
Self-attention heads: 12 <br />
Parameters: ~110 M <br />
Input length: Up to 512 tokens <br />

#### Each Transformer Layer Includes:
- Input
- LayerNorm
- Multi-Head Self-Attention (12 heads in base)
- Add and Norm
- Feed Forward Network (FFN)
- Add and Norm
- Output

#### Special Tokens
- [CLS]: Added at the beginning. Its output embedding is often used for classification.
- [SEP]: Separates segments (used in sentence-pair tasks)

#### Pretraining Objectives
1) Masked Language Modeling (MLM)
- Randomly masks 15% of tokens and predicts them.
- Enables bidirectional context learning.

2) Next Sentence Prediction (NSP)
- Trains the models to understand sentence relationships (50% of the time the second sentence is next, 50% is random).


#### Fine-tuning
- Classification: Use [CLS] embedding
- QA: Use start/end token scores over sequence.
- NER: Use token level outputs.


#### Mathematics
1) LayerNorm (before attention):
$X_{norm1} = LayerNorm(X)$
$\text{LayerNorm}(x) = \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} \cdot \gamma + \beta$ <br />
Definitions: <br />
$x \epsilon R^d$
$\mu = \frac{1}{d} \sum_{i=1}^{d} x_i \quad \text{(mean of the input)}$ <br />
$\sigma^2 = \frac{1}{d} \sum_{i=1}^{d} (x_i - \mu)^2
$<br />
$\(\gamma, \beta \in \mathbb{R}^d\)$ are trainable parameters.

