## 📊 Results: Standard Gradient Descent vs. RMSprop

Both optimizers were trained for **150 epochs** using a learning rate of $\alpha = 0.1$ (with rmsprop $\decay_rate or beta = 0.9$).

| Optimization Trajectory | Loss Convergence |
| :---: | :---: |
| ![Oscillations in BGD vs RMSprop](src/assets/plot1.png) | ![Loss vs Epochs for BGD and RMSprop](src/assets/plot2.png) |

### Key Takeaways
* **Faster Convergence with Fewer Oscillations:** As shown on the left, **RMSprop** dampens vertical oscillations because of the adaptive learning rate and accelerates smoothly along the valley to reach the global minimum at $(0, 0)$. **Standard (Batch) Gradient Descent** gets trapped bouncing back and forth across the steep y-axis.
* **Near-Zero Final Loss:** As shown on the right, **RMSprop** drops the loss to nearly zero (**$0.024$**) within 150 epochs, while **Standard GD** stalls early at a high loss of **$22.5$**.
