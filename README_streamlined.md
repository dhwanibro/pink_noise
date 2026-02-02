# 1/f Noise Analysis - Indian Classical Music 

Replication of Voss & Clarke (1978) methodology applied to Indian classical music dataset.


## Methodology

### Data
- **Dataset**: `indian-music-raga` from Kaggle
- **Size**: 82 WAV files across 8 ragas
- **Ragas**: Yaman, Bageshree, Bhoop, Malkauns, Sarang, DKanada, Bhairavi, Asavari

### Pipeline

1. **Load audio** (mono, native sample rate)
2. **Extract RMS energy** (50ms frame, 20ms hop) - per Voss & Clarke
3. **Compute PSD** (Welch method)
4. **Fit power-law** in log-log space (0.05-2 Hz range)
5. **Aggregate by raga** for comparison

### What Was Removed from Original Analysis
- F0 (fundamental frequency) tracking - not in original paper
- R² quality metrics - unnecessary for core result
- Duration filtering - all files valid
- Multiple visualizations - one plot sufficient

## Key Result

**Mean slope across 82 files: -1.01 (σ = 0.17)**

Slopes close to -1.0 confirm 1/f (pink noise) structure in Indian classical music power fluctuations, consistent across different ragas.

| Raga       | Mean Slope | Std Dev | n |
|------------|-----------|---------|---|
| Yaman      | -1.05     | 0.07    | 5 |
| Bageshree  | -1.04     | 0.22    | 6 |
| Malkauns   | -1.02     | 0.04    | 5 |
| Bhoop      | -1.04     | 0.06    | 5 |


## Run

```bash
python streamlined_analysis.py
```
## Reference

Voss, R. F., & Clarke, J. (1978). "1/f noise" in music: Music from 1/f noise. *The Journal of the Acoustical Society of America*, 63(1), 258-263.

---

## Scientific Argument

**Testing N=1 file**: "This recording has slope ≈ -1" → could be chance  
**Testing N=82 files**: "Indian classical music consistently exhibits 1/f noise (p << 0.001)" → robust finding
