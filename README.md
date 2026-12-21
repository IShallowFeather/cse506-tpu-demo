# 為什麼 92 TOPS 不等於跑得快？

CSE506 論文報告與可重現的 SCALE-Sim 對照。比較第一代 Google TPU 的理論峰值、權重頻寬、陣列利用率與服務尾延遲。

- `CSE506_TPU_Demo.html`：六頁離線互動簡報，下載後用瀏覽器開啟。
- `TALK-10MIN.md`：按頁碼、動作與時間切段的十分鐘逐字稿。
- [scale-sim-demo.zip](./scale-sim-demo.zip)：完整離線演示包；解壓後的 `scale-sim/` 內含設定、執行腳本及原始報表，不是上游原始程式的複本。

## 重現實驗

先下載並解壓上面的實驗包，再於解壓後的目錄執行。使用 Python 3.12。首次安裝依賴需要網路。裝好後可以離線重跑。

```sh
cd scale-sim
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
sh run.sh
```

腳本依序跑 8、16、32 words/cycle，比對 `runs/` 新輸出與 `results/` 的三份 COMPUTE_REPORT.csv。只有全數一致才顯示 PASS。GEMM B（96×96×96）報表：

| 模擬頻寬 (words/cycle) | 總週期 | 等待週期 |
|---:|---:|---:|
| 8 | 9,271 | 4,736 |
| 16 | 5,364 | 829 |
| 32 | 4,535 | 0 |

第 4 頁是有假設的解析上限；第 5 頁是另一組小型陣列模擬的既有報表，不是真 TPU 實測。滑桿不會觸發模擬器。

## 來源

- Jouppi et al., [In-Datacenter Performance Analysis of a Tensor Processing Unit](https://arxiv.org/abs/1704.04760), ISCA 2017.
- [SCALE-Sim 上游 GitHub](https://github.com/scalesim-project/SCALE-Sim)；實驗鎖定 [v2.0.2](https://pypi.org/project/scalesim/2.0.2/)。
