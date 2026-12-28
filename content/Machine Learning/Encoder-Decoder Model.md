---
title: Encoder-Decoder Model
tags:
  - dl
date: 2026-07-03
aliases:
  - encoder-decoder model
  - machine translation
  - cross-attention
---
*Encoder-decoder* models are used in sequence-to-sequence tasks, where one text string is converted into another.

Translation between languages is an example of a sequence-to-sequence task. A common approaches is to use both an encoder (to compute a good representation of the source sentence) and a decoder (to generate the sentence in the target sentence). This is called an encoder-decoder model.

Consider translating from English to French. The [[Encoder Model|encoder]] receives the sentence in English and processes it through a series of [[Transformer|transformer layers]] to create an output representation for each token. During training, the [[Decoder Model|decoder]] receives the ground truth translation in French and passes it through a series of transformer layers that use [[Masked Self-Attention|masked self-attention]] and predict the following word at each position. However, the decoder layers also attend to the output of the encoder. Thus, each French output word is conditioned on the previous output words *and* and the source English sentence.

![[Machine Translation-1782926851160.webp]]

## Cross-attention
This is achieved by modifying the transformer layers in the decoder. Originally, these used masked-self attention, followed by a neural network applied individually at each embedding. A new self-attention layer is added between these two components, in which the decoder embeddings attend to to the encoder embeddings. This uses a version of self-attention known as *encoder-decoder attention* or *cross attention*, where the queries are computed from the decoder embeddings and the keys and values are from the encoder embeddings.

![[Machine Translation-1782927031950.webp|563]]

What is cross-attention used for?::Used in encoder-decoder architectures to allow the decoder to attend to the encoder's output representations.
<!--SR:!fsrs,2027-01-25T00:03:51.723Z,142,142.16696858,2.95933514,2,5,0,0,2026-09-05T00:03:51.723Z-->

In cross-attention, the queries are computed from {=decoder=} embeddings.
<!--SR:!fsrs,2027-05-06T23:50:44.116Z,137,136.52358181,1.99446196,2,3,0,0,2026-12-20T23:50:44.116Z-->
+++

In cross-attention, keys and values are from {=encoder=} embeddings.
<!--SR:!fsrs,2027-01-15T05:03:54.546Z,49,48.73243094,2.97863464,2,4,0,0,2026-11-27T05:03:54.546Z-->
+++

Why are queries computed from decoder embeddings, while keys and values are computed from encoder embeddings?::The decoder contains the sequence representations we want to update, so it provides queries. The encoder contains the sequence representations from which we want to retrieve information, so it provides keys and values.
<!--SR:!fsrs,2027-01-25T00:29:32.195Z,49,48.55964622,2.09745544,2,4,0,0,2026-12-07T00:29:32.195Z-->





