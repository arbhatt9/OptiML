# OptiML (Hypothesis-driven MCTS CUDA optimization)

Run:
```bash
python -m smithy.main   --cu-file examples/kernel_layernorm.cu   --arch sm_80   --model gpt-5-mini   --budget 6   --log-file run_logs/run.log   --report-dir results   --report-tag hist   --save-code
```

No LLM mode:
```bash
python -m smithy.main --cu-file examples/kernel_layernorm.cu --arch sm_80 --no-llm
```
