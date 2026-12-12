![Duanxiang Liu · EDA Algorithm Engineer · 3D IC Placement and Parallel Computing](placement.svg)

I build **3D global placement** algorithms that choose a die and a position for each cell in a stacked chip. My goal is to shorten wires and reduce connections between dies while leaving enough room for routing.

I write parallel kernels in **C++ and CUDA**, use **Python and PyTorch** for numerical experiments, and build **AI agent** workflows for development and code review.

## Interactive projects

### [True3D-GP Viewer](https://duanxiangliu.github.io/True3D-GP-Viewer/)

Explore a simulated two-die layout. Select a cell to trace its connections across layers, then turn on the density map to see where cells cluster.

[Open the 3D viewer](https://duanxiangliu.github.io/True3D-GP-Viewer/) · [Source](https://github.com/DuanxiangLiu/True3D-GP-Viewer) · [Feedback](https://github.com/DuanxiangLiu/True3D-GP-Viewer/issues)

### [AlgoBench](https://duanxiangliu.github.io/AlgoBench-pages/)

Did an algorithm improve across the benchmark suite, or did a few cases move the average? Paste paired results to inspect individual regressions, compare metrics and estimate 95% confidence intervals in your browser.

[Compare results](https://duanxiangliu.github.io/AlgoBench-pages/) · [Repository](https://github.com/DuanxiangLiu/AlgoBench-pages) · [Feedback](https://github.com/DuanxiangLiu/AlgoBench-pages/issues)

## Patent and selected publications

| Year | Work |
| --- | --- |
| 2026 | **Patent · [CN121525623B](https://patents.google.com/patent/CN121525623B/zh)** · Chiplet partitioning and hybrid bonding pad assignment using 3D placement |
| 2025 | **DAC** · [Differentiable Net-Moving and Local Congestion Mitigation for Routability-Driven Global Placement](https://doi.org/10.1109/DAC63849.2025.11133117) |
| 2024 | **Integrated Circuits and Embedded Systems** · [Electrostatic-based fixed-outline floorplanning considering module flipping and whitespace redistribution](https://service.jices.cn/CN/10.20193/j.ices2097-4191.2024.01.007) · First author |
| 2023 | **ICCAD** · [Handling Orientation and Aspect Ratio of Modules in Electrostatics-based Large Scale Fixed-Outline Floorplanning](https://doi.org/10.1109/ICCAD57390.2023.10323841) |
