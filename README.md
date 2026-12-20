# WaveGate

**WaveGate: Frozen-Expert Fusion for Unified Physical-Digital Face Attack Detection**

Gyeongmin Lee, Gwiok Lee, Junseok Ko, SeoungHee Lee, Taekyoung Kwon
Yonsei University, Seoul, Korea

IEEE/CVF Winter Conference on Applications of Computer Vision (WACV) 2027

---

Face anti-spoofing and deepfake detection defend the same interface against
different attacks, but a deployed endpoint has to decide whether a face is live
*before* the attack class is known. WaveGate is a frozen-expert hybrid that gates a
wavelet-enhanced DINOv2 representation against an NPR statistical residual through
a 2.0 M-parameter fusion head, from one RGB frame, at one operating point.

The transfer study gives a design rule: physical-spoof transfer is governed by the
adaptation recipe (+12.0 AUC on OULU-NPU), digital-forgery transfer by the encoder
generation (+8.0 AUC on DiFF), and each factor barely moves the other family.

## Release status

Code, configs, dataset manifests, per-model results and trained checkpoints are
being prepared for release here. Face datasets are not redistributable and will be
documented with acquisition instructions instead.

## Contact

Gyeongmin Lee — rush2world@yonsei.ac.kr
Taekyoung Kwon — taekyoung@yonsei.ac.kr
