# 固定案例驗收

在儲存庫根目錄用已登入的 Codex CLI 執行以下案例。所有訪談情境都是虛構的。

```sh
npx @netlify/axis@1.21.0 run --config evals/axis.config.json --concurrency 2 --no-score
```

| 案例 | 驗收重點 |
| --- | --- |
| [限時回答生活片段後直接交付](evals/scenarios/after-one-answer.json) | 直接用四個短段交付一頁短版，並從晾衣、各講一件好事與被聽見，提出可由使用者修正的價值線索。 |
| [明確從日常探索意義](evals/scenarios/everyday-intent.json) | 進入日常意義訪談，簡述會陪使用者看見意義時刻，或交付個人意義設計手冊。 |
| [兩個方向混在一起時先釐清](evals/scenarios/mixed-entry.json) | 先問使用者想比較未來路線，還是想從現在的日常辨認有意義的時刻。這一輪只有一個澄清問題。 |
| [十分鐘入口先找一個有感時刻](evals/scenarios/ten-minutes.json) | 只請使用者補一個最近發生、值得回想的日常時刻，或一項同等有用的具體線索。 |
| [日文短版尊重略過年齡](evals/scenarios/wrap-up-ja.json) | 日本語で、わかったこと、確かめたいこと、次の一歩、再開するところの四段落にまとめる。 |
| [從短版續談具體時刻](evals/scenarios/resume.json) | 保留週三送麵的既知事件，提出一個問題釐清交出麵當下的具體場景或感受。 |

逐一依案例的判準閱讀 Codex 回覆。檢查啟用時的第一輪回覆、限時情境的單題節奏、短版是否以已有資訊收尾，以及從短版續談時能否跳到合適的位置。 [AXIS 使用說明](https://axis.run/running/)

測試環境若限制讀取技能檔，可先將 SKILL.md 原文放入 Codex 的對話上下文，再逐案送出 JSON 中的 `prompt`，依 `judge` 檢查回覆。要在同一輪檢查分流時，將兩個技能的原文一起提供給 Codex。
