# firmware-debugging-notes

## Repo 定位

這個 repository 用來整理 Firmware Debugging 的思維、流程與可公開的經驗框架。
它不是問題清單，也不是零散指令收集，而是幫助自己把 debug 經驗沉澱成之後能重用、能面試輸出、又不會碰到公司機密的知識結構。

## 如何建立 Firmware Debugging 思維

- 先釐清現象，再區分症狀、假設、證據與結論。
- 不急著跳到修法，先建立可驗證的 root cause 路徑。
- 把 debug 當成縮小範圍與排除假設的過程，而不是單次運氣解題。

## 如何做 Root Cause Analysis

- 定義問題邊界：什麼壞了、何時發生、是否可重現、影響範圍多大。
- 蒐集證據：log、core dump、trace、memory 狀態、thread 狀態、版本差異。
- 建立假設：列出最可能的原因，逐一驗證與排除。
- 固定結論：根因、修正方式、預防措施與後續驗證。

## 如何整理實際工作中的 Debug 經驗

- 用抽象化方式描述平台、元件與症狀，避免暴露公司機密。
- 只保留對理解有幫助的因果脈絡、工具使用方式與決策過程。
- 每個 case 最好都能留下現象、證據、根因、修法與反思。

## 學習順序

1. 先建立 debug mindset 與 RCA 基礎。
2. 再補上 log、GDB、core dump、memory leak、race condition 等常見工具與場景。
3. 接著整理 unit test、code review 與 issue investigation workflow。
4. 最後把 case study 與 interview questions 變成長期可重用素材。

## 建議閱讀順序

1. [Debugging Mindset](docs/01-debugging-mindset.md)
2. [Root Cause Analysis](docs/02-root-cause-analysis.md)
3. [Log 分析](docs/03-log-analysis.md)
4. [GDB 基礎](docs/04-gdb-basics.md)
5. [Core Dump 分析](docs/05-core-dump-analysis.md)
6. [Memory Leak 除錯](docs/06-memory-leak-debugging.md)
7. [Race Condition 除錯](docs/07-race-condition-debugging.md)
8. [Unit Test 策略](docs/08-unit-test-strategy.md)
9. [Code Review Checklist](docs/09-code-review-checklist.md)
10. [Issue Investigation Workflow](docs/10-issue-investigation-workflow.md)
11. [Case Study Template](docs/11-case-study-template.md)
12. [面試題整理](docs/12-interview-questions.md)

## 文件結構

- `docs/`：各章節骨架
- `templates/`：章節模板、面試題模板與 debug case 模板
- `progress/`：學習進度與複盤 checklist

## 進度追蹤 Checklist

完整版本請看 [progress/learning-checklist.md](progress/learning-checklist.md)。

- [ ] Debugging Mindset
- [ ] Root Cause Analysis
- [ ] Log 分析
- [ ] GDB 基礎
- [ ] Core Dump 分析
- [ ] Memory Leak 除錯
- [ ] Race Condition 除錯
- [ ] Unit Test 策略
- [ ] Code Review Checklist
- [ ] Issue Investigation Workflow
- [ ] Case Study Template
- [ ] 面試題整理
- [ ] 完成第一輪閱讀
- [ ] 每章補上至少 1 個可公開的 debug 例子
- [ ] 完成 3 個抽象化 case study
- [ ] 每章整理至少 2 到 3 題面試題
- [ ] 完成一次整體複盤
