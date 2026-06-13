*Insurance Prediction Model

This is an Artificial Neural Network (ANN) project to predict insurance charges using TensorFlow & Keras.

## Installation
```bash
pip install pandas scikit-learn tensorflow
```

### Workflow
1. **Data Prep:** Loaded `insurance.csv`, encoded categorical features, and split data (80% train, 20% test).
2. **Scaling:** Normalized `age` and `bmi` using `StandardScaler`.
3. **Model:** Built an ANN (Input -> Dropout -> Dense 32 -> Output 1).
4. **Training:** Trained for 50 epochs using `Adam` optimizer and `MSE` loss.
5. **Saved:** Exported model as `insurance_model.h5`.

## 📈 Evaluation
- Performance measured using **R² Score**.
