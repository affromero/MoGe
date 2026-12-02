# Fork changes

- Let the parent project select its existing PyTorch and torchvision index,
  so the MoGe package can resolve in that environment.
- Depend on the existing OpenCV package to avoid installing two distributions
  that both own the `cv2` module.
