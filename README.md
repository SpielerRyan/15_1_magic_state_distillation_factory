# The 15:1 Magic State Distillation Factory
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1ydz1dPeZZ_11SXjkln8QadTtIflHUUkI#scrollTo=EwfyFqn90dCR)

One often has to account for the action of non-Clifford gates via something like magic state distillation, which we study in this repository.  We do so using the 15:1 distillation circuit that utilizes the [[15,1,3]] Punctured Reed Muller Code.  This code has a transversal $T$ gate, which we combine with the fact that $T$ and $Z$ commute to study in stim.  This enables a quick study of the extent to which it makes magic states subjected to dephasing noise less noisy.  We then study more intricate noise models in cirq.

---

## Technical Highlights
* **The [[15,1,3]] Punctured Reed-Muller Code**: We define the X checks of the Reed-Muller code and a helper function to process the necessary Pauli strings.  We implement this in both stim and cirq.
* **The 15:1 Distillation Circuit**: Initializes in the $\vert + \rangle^{\otimes 15}$ and projects to the code space of the Reed-Muller Code by measuring the X checks.  It then randomly injects Z errors then measures X checks again as well as the logical X operator.  We implement this in both stim and cirq.
* **Postselection**: When running the circuit, we discard any states that violate an X check.  When implementing in stim, we make two plots (shown below) to examine the error probability and the acceptance rate.  The engineering upshot is that low noise makes better states with fewer tries.
* **Other Noise in Cirq**: We examine depolarizing and amplitude damping in cirq, manually using $T$ where necessary.  We record the acceptance rate and logical error rate. 

---

## How to Run

This project is completely self-contained and designed to run directly in the cloud via Google Colab. 

1. Click the **Open in Colab** badge at the top of this file.
2. Execute the cells from top to bottom.
3. Note that the stim and cirq sections are independent.

---

<img width="1418" height="516" alt="image" src="https://github.com/user-attachments/assets/f565ef9b-d742-4727-8603-fd2ee7245d8b" />
