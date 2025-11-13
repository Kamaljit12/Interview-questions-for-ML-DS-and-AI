# 🔁 Recurrent Neural Networks (RNNs) — 30 Interview Questions and Answers

---

### **1. What is a Recurrent Neural Network (RNN)?**
RNN is a type of neural network where connections form a **directed cycle**, allowing information to persist across time steps. It is mainly used for **sequential data** like text, time series, or speech.

---

### **2. How does an RNN differ from a feedforward neural network?**
RNNs have **memory**, meaning outputs depend on both current input and previous states. Feedforward networks process inputs independently.

---

### **3. What are the main applications of RNNs?**
- Natural Language Processing (NLP)
- Speech recognition
- Time series forecasting
- Machine translation
- Sentiment analysis

---

### **4. What is the vanishing gradient problem in RNNs?**
During backpropagation, gradients can become extremely small, making it difficult for the network to learn long-term dependencies.

---

### **5. How is the vanishing gradient problem solved?**
By using architectures like **LSTM** and **GRU**, which have gating mechanisms to preserve gradients over long sequences.

---

### **6. What is an LSTM network?**
Long Short-Term Memory (LSTM) is a special RNN architecture with three gates:
- **Input gate** – controls information flow into the cell
- **Forget gate** – decides what to discard
- **Output gate** – controls what to output

---

### **7. What is a GRU?**
Gated Recurrent Unit (GRU) is a simplified version of LSTM with **two gates** (reset and update), reducing computation while maintaining performance.

---

### **8. Difference between LSTM and GRU?**
| Feature | LSTM | GRU |
|----------|------|-----|
| Gates | 3 (input, forget, output) | 2 (update, reset) |
| Complexity | Higher | Lower |
| Performance | Good for long dependencies | Faster and efficient |

---

### **9. What is the role of hidden state in RNN?**
The hidden state stores information from previous inputs to maintain **temporal context** in the sequence.

---

### **10. What is a cell state in LSTM?**
It acts as the **memory** of the network, carrying relevant information across long sequences.

---

### **11. What is backpropagation through time (BPTT)?**
An extension of backpropagation used in RNNs where gradients are propagated backward through each time step.

---

### **12. What are exploding gradients?**
When gradients become too large during training, leading to unstable updates. Controlled using **gradient clipping**.

---

### **13. What is gradient clipping?**
A method to cap gradients at a threshold to prevent exploding gradients.

---

### **14. Why do we need sequence padding in RNNs?**
To make all input sequences of equal length for efficient batch processing.

---

### **15. What is masking in RNNs?**
Masking helps ignore padded values during training so they don’t affect learning.

---

### **16. What are bidirectional RNNs?**
They process data in both **forward and backward directions**, capturing past and future context simultaneously.

---

### **17. What is a many-to-many RNN architecture?**
It outputs a sequence for each input (e.g., machine translation).

---

### **18. What is a many-to-one RNN architecture?**
It generates a single output from a sequence (e.g., sentiment analysis).

---

### **19. What is teacher forcing?**
A training strategy where the target output from the previous step is fed as input to the current step.

---

### **20. What is sequence-to-sequence (Seq2Seq)?**
An encoder-decoder RNN architecture used in translation and text summarization tasks.

---

### **21. What is the difference between encoder and decoder in Seq2Seq?**
- **Encoder:** Processes input sequence and produces a context vector.  
- **Decoder:** Generates output sequence from that vector.

---

### **22. What is the context vector?**
A fixed-length representation of the entire input sequence passed to the decoder.

---

### **23. Why are RNNs not good for long-term dependencies?**
Because gradients either vanish or explode over long sequences, causing loss of distant information.

---

### **24. How do attention mechanisms improve RNNs?**
They allow the model to focus on relevant parts of the input rather than relying only on a fixed-length vector.

---

### **25. What are limitations of RNNs?**
- Sequential processing (slow training)  
- Vanishing/exploding gradients  
- Difficulty handling very long sequences

---

### **26. What are alternatives to RNNs?**
Transformers, Temporal Convolutional Networks (TCN), and attention-based models.

---

### **27. What is the use of dropout in RNNs?**
Used as a regularization method to prevent overfitting by randomly dropping neurons during training.

---

### **28. How are RNNs trained efficiently?**
- Truncated BPTT  
- Gradient clipping  
- Batch normalization  
- Using optimized architectures like LSTM/GRU

---

### **29. What is the difference between online and batch training in RNNs?**
- **Online:** Updates weights after each sequence.  
- **Batch:** Updates after processing multiple sequences.

---

### **30. Name a few frameworks for implementing RNNs.**
TensorFlow, PyTorch, Keras, JAX.

---

**Summary:**  
RNNs are powerful for sequential data but limited by gradient issues and slow training. Modern architectures like **LSTM, GRU, and Transformers** have largely replaced traditional RNNs in practical applications.
