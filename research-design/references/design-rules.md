# Design Rules

`research-design` 要输出真正可执行的设计，而不是方法名堆砌。

## Minimum design checklist

至少尽量明确：
- research question
- main hypothesis or target claim
- unit of analysis
- required data / inputs
- key variables or representations
- method
- metrics
- baseline
- ablation
- robustness checks
- major risks
- fallback path

## Design quality rule

如果一个设计读完后，execution 仍然不知道下一步要跑什么，那么这个设计还不够好。

## Risk rule

高风险点要显式写出，例如：
- 数据不可得
- 标注成本过高
- 识别假设太强
- 实验成本过高
- 外部依赖难以满足
