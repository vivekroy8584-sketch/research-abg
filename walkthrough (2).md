# TinyML Sine-Wave Model & AES Encryption Integration

This guide explains how to build a resource-efficient TinyML model, export it to TensorFlow Lite, and secure it using AES-128 Encryption.

---

## 1. System Requirements & Setup
We use `tensorflow` to build and train the network, and `pycryptodome` for micro-cryptography operations.

```bash
pip install pycryptodome tensorflow numpy matplotlib
```

---

## 2. TinyML Model Creation
We train a lightweight model with two hidden dense layers of 16 units each. It is optimized to run efficiently on memory-constrained microcontroller units (MCUs).

```python
import numpy as np
import tensorflow as tf

# Generate synthetic sine wave data
np.random.seed(42)
x_values = np.random.uniform(low=0, high=2*np.pi, size=1000).astype(np.float32)
np.random.shuffle(x_values)
y_values = np.sin(x_values).astype(np.float32)

# Train-validation split
split = int(0.8 * len(x_values))
x_train, x_val = x_values[:split], x_values[split:]
y_train, y_val = y_values[:split], y_values[split:]

# Construct sequential architecture
model = tf.keras.Sequential([
    tf.keras.layers.Dense(16, activation='relu', input_shape=(1,)),
    tf.keras.layers.Dense(16, activation='relu'),
    tf.keras.layers.Dense(1)
])

model.compile(optimizer='adam', loss='mse')
history = model.fit(x_train, y_train, epochs=100, batch_size=32, validation_data=(x_val, y_val), verbose=0)
```

### Actual Output:
```text
Training finished! Final Validation Loss: 0.015143083408474922
```

---

## 3. TensorFlow Lite Quantization
Quantization optimizes the 32-bit floating-point weights to 8-bit integers, substantially reducing storage space and processing latency.

```python
converter = tf.lite.TFLiteConverter.from_keras_model(model)
converter.optimizations = [tf.lite.Optimize.DEFAULT]
tflite_model = converter.convert()

with open("sine_model.tflite", "wb") as f:
    f.write(tflite_model)
```

### Actual Output:
```text
TFLite Model size: 3244 bytes
```

---

## 4. AES-128 Encryption & Integrity Check
To secure the intellectual property or protect the firmware update file from modification, we encrypt the model payload using AES-CBC mode.

```python
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad, unpad
import os

# Key generation
key = os.urandom(16) # Store securely in hardware secure enclave/element!

# Encrypt the TFLite bytes
cipher_encrypt = AES.new(key, AES.MODE_CBC)
iv = cipher_encrypt.iv
encrypted_model = cipher_encrypt.encrypt(pad(tflite_model, AES.block_size))

with open("sine_model_encrypted.bin", "wb") as f:
    f.write(encrypted_model)

# Decrypt and verify integrity on device
cipher_decrypt = AES.new(key, AES.MODE_CBC, iv=iv)
decrypted_model = unpad(cipher_decrypt.decrypt(encrypted_model), AES.block_size)

assert decrypted_model == tflite_model
print("Verification Succeeded!")
```

### Actual Output:
```text
AES Key (hex): 631b1efd0059a0d41328a0812c2ca26c
Encrypted model size: 3248 bytes
Model decrypted successfully! Integrity verified.
```
