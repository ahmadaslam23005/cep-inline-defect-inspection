# Development Documentation – Inline Computer‑Vision Inspection System (CEP)

## Document Control
| Property | Value |
|---|---|
| **Project** | Inline Defect Inspection using AI |
| **Version** | 1.0.0 |
| **Date** | 2026‑12‑08 |
| **Author** | OpenCode AI Agent |
| **Target Audience** | System architects, software engineers, QA, procurement, production staff |

---

## 1. Project Overview
**Goal:** Replace manual visual inspection with a high‑speed, computer‑vision‑driven inline inspection system that detects micro‑cracks, misalignments, and surface flaws on manufactured parts, and links each defect to upstream process parameters.

**Business Problem (IE Problem)**
- Manual inspection is slow, inconsistent across shifts, and often catches defects after value has been added downstream.
- Consequences: rework, scrap, warranty claims, customer dissatisfaction.

**AI Solution**
- High‑speed industrial cameras + Convolutional Neural Networks (CNN) or Vision Transformers (ViT) for multimodal anomaly detection.
- Real‑time inference on edge hardware, automatic defect flagging, data logging, and traceability to process settings.

---

## 2. System Requirements

| Category | Requirement |
|---|---|
| **Functional** | - Capture frames at ≥ 60 fps.<br>- Detect defects ≥ 0.1 mm.<br>- Flag defects with < 200 ms latency.<br>- Log defect image, score, timestamp, and process parameters.<br>- Integrate with MES/SCADA via OPC‑UA or REST. |
| **Non‑functional** | - Reliable 24/7 operation.<br>- False‑positive rate < 2 %.<br>- Mean time to detect (MTTD) < 1 s.<br>- Operate in temperature 0‑50 °C, humidity 5‑80 %. |
| **Hardware** | - Industrial camera (global shutter, 5 MP).<br>- C‑mount lens (8 mm).<br>- LED ring light, 24 V, 5000 K.<br>- Edge GPU: NVIDIA Jetson AGX Orin (32 GB).<br>- Frame‑grabber (PCIe‑x4).<br>- Industrial PC (i7, 16 GB RAM, 512 GB SSD). |
| **Software** | - OS: Ubuntu 22.04 LTS (64‑bit).<br>- Vision libraries: OpenCV 4.x.<br>- DL frameworks: PyTorch 2.x, TensorRT 8.x.<br>- Inference runtime: ONNX Runtime, TensorRT.<br>- Annotation tool: CVAT or LabelImg.<br>- MES integration: OPC‑UA client, REST API. |
| **Environment** | - Power: 12 V ± 5 %, max 400 W.<br>- Network: Ethernet 1 Gbps, optional Wi‑Fi fallback. |
| **Safety** | - Compliance with IEC 62061 / ISO 13849 for safety‑related parts of control systems. |

---

## 3. High‑Level Architecture
```
┌─────────────────────┐
│  Industrial Camera   │
│  (global shutter)    │
└─────────┬───────────┘
          │  GigE/USB3
          ▼
┌─────────────────────┐
│   Frame Grabber      │  (PCIe‑x4, 12 GB/s)
└───────┬─────────────┘
        │
        ▼
┌─────────────────────┐
│   Edge GPU (Jetson) │  TensorRT / ONNX
└───────┬─────────────┘
        │  Inference (<20 ms/frame)
        ▼
┌─────────────────────┐
│   Defect Decision   │  Threshold + Multimodal score
└───────┬─────────────┘
        │
        ▼
┌─────────────────────┐
│   MES/SCADA Integration│ OPC‑UA / REST
└─────────────────────┘
```

*Figure 1 – System Block Diagram (placeholder).*

---

## 4. Development Phases

| Phase | Key Activities | Deliverables |
|---|---|---|
| **4.1 Requirements Capture** | Stakeholder workshops, define defect classes, process parameters to capture. | SRS document, priority matrix. |
| **4.2 Hardware Procurement & Integration** | Purchase camera, lens, lighting, Jetson, frame‑grabber; assemble on test bench. | Working capture pipeline (raw frames). |
| **4.3 Data Collection** | Run production line, capture ~10 k annotated images per defect type; log temperature, pressure, speed. | Raw dataset, process‑sensor CSV files. |
| **4.4 Annotation** | Use CVAT to label micro‑cracks, misalignments, scratches; add metadata (shift, machine ID). | Annotated dataset (XML/JSON). |
| **4.5 Model Development** | - Baseline CNN (EfficientNet‑B0).<br>- ViT variant (Swin‑T).<br>- Train with transfer learning, data augmentation.<br>- Optimize with TensorRT. | Trained model (.engine, .onnx), inference latency benchmark. |
| **4.6 Multimodal Fusion** | Combine visual anomaly score with sensor thresholds (e.g., temperature > X). | Fusion layer code, validation metrics (precision/recall). |
| **4.7 Real‑time Integration** | Deploy model to Jetson, implement C++/Python node, hook to frame grabber, create defect flag signal. | Running inline pipeline, <200 ms end‑to‑end latency. |
| **4.8 MES/SCADA Integration** | Define OPC‑UA nodes or REST endpoints: `DefectDetected`, `PartID`, `Parameters`. | Integration scripts, documentation for MES team. |
| **4.9 Testing & Validation** | - Unit tests for each module.<br>- System‑level testing on‑line for 2‑4 weeks.<br>- Confusion matrix, ROC analysis.<br>- False‑positive/negative audit. | Test reports, acceptance criteria sign‑off. |
| **4.10 Deployment & Training** | Roll out to production line, train operators on HMI, establish data‑review cadence. | SOP, operator training material, monitoring dashboards. |
| **4.11 Continuous Improvement** | Periodic retraining with new defect types, online‑learning pipeline, drift detection. | Retraining pipeline, model versioning scheme. |

---

## 5. Code Organization (Suggested)

```
CEP_Inspection/
├── hardware/              # Drivers, frame‑grabber utils
│   └── camera_node.py
│   └── led_controller.py
├── inference/             # Model loading & TensorRT engine
│   └── detector.py
│   └── fusion.py        # multimodal score combine
├── pipeline/              # Orchestrator: capture → preprocess → infer → decide
│   └── inspection_pipeline.py
├── communication/        # OPC‑UA / REST client
│   └── opc_client.py
│   └── rest_client.py
├── utils/                # Logging, config, helpers
│   └── logger.py
│   └── config.yaml
├── tests/                # Unit & integration tests
│   └── test_camera.py
│   └── test_inference.py
│   └── test_pipeline.py
├── docs/                 # This documentation
│   └── Development_Documentation.md
└── README.md
```

**Key Modules**
- `camera_node.py`: wraps GStreamer/V4L2, outputs raw BGR frames at target FPS.
- `detector.py`: loads `.engine`, runs inference, returns anomaly score + heatmap.
- `fusion.py`: `score_final = w_visual * score_vis + w_sensor * score_sensor`.
- `inspection_pipeline.py`: main loop, timing, frame grabbers, triggers reject/accept solenoid.
- `opc_client.py`: OPC‑UA client (ua‑python) writes `DefectDetected` node, part ID, timestamp.

All code should be version‑controlled (Git) and follow a **PEP‑8** / **Black** formatting style.

---

## 6. Data Management

| Item | Description | Storage |
|---|---|---|
| **Raw Images** | 5 MP, 8‑bit BGR, ~3 MB each. | SSD (`/data/raw/`) – rotated weekly. |
| **Annotated XML/JSON** | CVAT export, includes bounding‑boxes / segmentation masks. | `annotations/` – backed up to network share. |
| **Process Sensor Logs** | Timestamped CSV: temperature, pressure, line speed, machine ID. | InfluxDB (time‑series) + PostgreSQL for relational queries. |
| **Model Files** | `.onnx`, `.engine`, associated metadata (class map). | `models/` – signed for provenance. |
| **Metrics & Logs** | Inference latency, FP/FN counts, system health. | Prometheus + Grafana dashboards. |

**Data Pipeline Example (pseudo‑code)**
```python
def collect_shift_data(shift_id):
    frames = camera.capture_batch(n=5000)
    sensors = read_sensors()                     # OPC‑UA read
    annotate_if_needed(frames)                  # optional pseudo‑label
    store_raw(frames, shift_id)
    store_sensors(sensors, shift_id)
```

---

## 7. Model Training Workflow

1. **Split** dataset: 70 % train, 15 % validation, 15 % test (stratified by defect type).  
2. **Augmentation**: random brightness/contrast, Gaussian noise, random cropping, mirror flip.  
3. **Loss**: Focal Loss + Dice Loss (for imbalanced defect classes).  
4. **Optimizer**: AdamW, lr = 1e‑4, cosine annealing.  
5. **Early Stopping**: patience = 5 epochs, monitor mAP@0.5.  
6. **Export**: `torch.onnx.export` → `trtexec` → `*.engine` (FP16).  
7. **Validation**: Compute confusion matrix, ROC AUC, average precision.  
8. **Latency Test**: `trtexec --batch=1 --fp16` on Jetson, target <20 ms.

*All training scripts reside in `scripts/train_*.py` and use a `config.yaml` for hyper‑parameters.*

---

## 8. Integration with MES/SCADA

| Interface | Direction | Data Items | Protocol |
|---|---|---|---|
| **Defect Detection** | → MES | `part_id`, `defect_type`, `confidence`, `timestamp`, `process_params` | OPC‑UA `Variable` nodes; REST POST `/api/defects` |
| **Process Parameter Sync** | ← MES | Set‑points for temperature, pressure, line speed | OPC‑UA `Read/Write` |
| **Status Commands** | ← MES | `reset_counter`, `calibrate_camera` | REST `PUT /admin/` |
| **Health Heartbeat** | → MES | `system_ok`, `gpu_temp`, `frame_rate` | OPC‑UA `Monitoring` |

**Sample OPC‑UA Node Set**
```
/Inspection/Defect/Type        (String)
/Inspection/Defect/Confidence  (Double, 0‑1)
/Inspection/Part/ID            (String)
/Inspection/Process/Temperature (Double)
/Inspection/Process/Pressure    (Double)
```

Implementation uses the `ua‑python` library; subscription model watches for camera triggers and writes values asynchronously.

---

## 9. Testing Strategy

| Level | Focus | Tools |
|---|---|---|
| **Unit** | Individual functions (camera grab, inference, fusion). | `pytest`, `unittest`. |
| **Integration** | End‑to‑end pipeline on test bench, verify <200 ms latency. | `python -m pytest -x`, custom timing harness. |
| **System** | 2‑week on‑line trial, statistical analysis of defect detection rates. | Jupyter notebooks for ROC, confusion matrix. |
| **Acceptance** | Sign‑off by production manager, compliance with SLA (≤2 % FP). | Report template, stakeholder review. |

**Test Data Sets**
- *Baseline*: 1 k defect‑free parts, 500 parts with known micro‑cracks.
- *Edge Cases*: Parts with reflective surfaces, varying lighting.

---

## 10. Safety & Compliance

- **Functional Safety**: Perform FMEA (Failure Mode and Effects Analysis) for camera failure, GPU overheating, communication loss.
- **CE Marking**: Ensure camera and lighting comply with EU safety; not mandatory for Pakistan but good practice.
- **Data Privacy**: No personal data captured; only part identifiers (non‑GDPR).
- **Electrical**: All equipment rated for industrial 24 V DC; proper grounding.

---

## 11. Localization – Material & Cost (Pakistan, 2025‑2026)

| # | Item | Spec | Approx. Cost (PKR) | Supplier |
|---|------|------|-------------------|----------|
| 1 | Industrial Camera (5 MP, global shutter) | Basler ace acA2500‑60gm | **45,000** | Automation Pakistan |
| 2 | C‑Mount Lens (8 mm, f/1.8) | Computar 8 mm | **12,000** | Local electronics retailer |
| 3 | LED Ring Light (24 V, 5000 K) | 2 A adjustable | **8,000** | Hilal Electronics |
| 4 | Edge GPU Module | NVIDIA Jetson AGX Orin 32 GB | **250,000** | NVIDIA partner (Karachi) |
| 5 | Frame Grabber (PCIe‑x4) | National Instruments PCIe‑1433 | **30,000** | Omniversol |
| 6 | Industrial PC (i7‑12700, 16 GB RAM, 512 GB SSD) | Custom build | **180,000** | Local assembler |
| 7 | Software (Open‑source) | OpenCV, PyTorch, TensorRT, CVAT | **0‑20,000** (optional support) | — |
| **Total** | — | — | **≈ 530,000 PKR** (≈ $3,200 USD) | — |

*Prices are market averages; bulk or educational discounts may reduce total by 10‑15 %.*

---

## 12. Applications & Impact Scenarios

| Sector | Typical Part | Defects Detected | Expected KPI Improvement |
|---|---|---|---|
| **Automotive** | Stamped body panels, weld seams | Micro‑cracks, mis‑alignment | –30 % warranty claims, +5 % yield |
| **Electronics** | PCB, solder joints | Solder bridges, missing components | >99 % first‑pass yield |
| **Pharmaceutical** | Pill tablets, coating | Surface cracks, coating unevenness | FDA/EMA compliance, batch release faster |
| **Food & Beverage** | Packaging, containers | Seal leaks, foreign objects | Reduced recalls, consumer safety |
| **Metalworking** | Bar stock, tubes | Surface scratches, corrosion spots | Lower rework, better surface finish |
| **Aerospace** | Turbine blades, airframe | Cracks, material inclusions | Critical safety compliance, predictive maintenance |

**Long‑Term Benefits**
- Shift inspection from *post‑process* to *inline*, saving up to 15 % of total production cost.
- Data‑driven closed‑loop process control: model feedback adjusts machine parameters in real time.
- Scalable: same pipeline can be re‑used for new product families with minimal retraining (add new classes, fine‑tune).

---

## 13. Novelty & Visual Assets (to be added)

| Novelty Aspect | Description |
|---|---|
| **Multimodal Fusion** | First‑of‑its‑kind real‑time fusion of visual anomaly scores with process‑sensor data to pinpoint root cause. |
| **High‑Speed ViT Inference** | Deploying Vision Transformers (>50 fps) on edge Jetson, outperforming classic CNNs on micro‑defects. |
| **Self‑Healing Annotation** | Semi‑automatic pseudo‑label generation reduces manual labeling effort by ~70 %. |
| **Defect‑to‑Traceability Layer** | Automatic linking of each defect image to shift, machine ID, and process parameters enables analytics. |

**Suggested Visuals (placeholders)**
- `![System Block Diagram](system_block_diagram.png)` – overall data flow.
- `![Defect Heatmap](defect_heatmap.png)` – model attention region overlaid on defective part.
- `![Before/After Comparison](before_after.png)` – manual inspection vs. CV detection.
- `![ROC Curve](roc_curve.png)` – model discrimination performance.
- `![Timeline Chart](timeline_chart.png)` – defect frequency vs. process parameter variation over a week.

*Images can be generated with Matplotlib/Seaborn, OpenCV overlays, or an external image‑generation API and placed in the `docs/images/` folder.*

---

## 14. Release Checklist

- [ ] Hardware assembled, camera streaming at target FPS.
- [ ] Dataset collected (≥10 k annotated images) and stored.
- [ ] Model trained, optimized, and latency <20 ms on Jetson.
- [ ] Multimodal fusion logic validated (precision/recall meet SLA).
- [ ] OPC‑UA/REST endpoints tested with MES sandbox.
- [ ] Safety FMEA completed, risk mitigation documented.
- [ ] User SOP and operator training material prepared.
- [ ] Monitoring dashboards (Grafana) live and showing real‑time metrics.
- [ ] Cost report approved (≈ 530 k PKR).
- [ ] Pilot production line scheduled (first 2‑week run).

---

## 15. Contact & Version History

| Version | Date | Author | Change Summary |
|---|---|---|---|
| 1.0.0 | 2026‑12‑08 | OpenCode AI Agent | Initial draft – problem definition, solution, methodology, architecture, cost, applications. |
| 1.1.0 | (future) | – | Add actual diagram images, pilot test results, refined cost quotes. |

*For questions or contributions, raise a ticket in the project repository or contact the system architect.*

---

**End of Development Documentation**

--- 

*All sections are intended to be living documents; update as the project progresses from pilot to full‑scale deployment.* 