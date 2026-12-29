# CHANGELOG about VRTL

VRTLのブランチで行われた変更点をまとめています

<!-- VV Please add changelog here VV -->

--- 2026.12.1-kinel.1 released at this time ---

--- 2026.12.0-kinel.2 released at this time ---

--- 2026.12.0-kinel.1 released at this time ---

--- 2026.11.1-kinel.1 released at this time ---

--- 2026.11.0-kinel.1 released at this time ---

--- 2026.10.1-kinel.1 released at this time ---

--- 2026.10.0-kinel.1 released at this time ---

--- 2026.9.1-kinel.1 released at this time ---

--- 2026.9.0-kinel.1 released at this time ---

--- 2026.7.0-kinel.2 released at this time ---

--- 2026.7.0-kinel.1 released at this time ---

--- 2026.6.0-kinel.1 released at this time ---

--- 2026.5.4-kinel.4 released at this time ---

--- 2026.5.4-kinel.3 released at this time ---

--- 2026.5.4-kinel.2 released at this time ---

--- 2026.5.4-kinel.1 released at this time ---

--- 2026.5.3-kinel.1 released at this time ---

--- 2026.3.2-kinel.1 released at this time ---

--- 2026.3.1-kinel.1 released at this time ---

--- 2026.3.0-kinel.1 released at this time ---

- fix(frontend): VRTL関連のタイムラインの説明がチュートリアルで空欄である問題を修正 - 2026/03/05 #271

--- 2025.12.2-kinel.4 released at this time ---

--- 2025.12.2-kinel.3 released at this time ---

--- 2025.12.2-kinel.2 released at this time ---

--- 2025.12.2-kinel.1 released at this time ---

--- 2025.12.0-kinel.1 released at this time ---

- fix(backend): VSTLでチャンネルミュートが適用されない問題を修正 - 2025/11/30 #260

--- 2025.10.2-kinel.1 released at this time ---
--- 2025.10.1-kinel.2 released at this time ---
--- 2025.10.1-kinel.1 released at this time ---
--- 2025.10.0-kinel.1 released at this time ---
--- 2025.9.0-kinel.1 released at this time ---
--- 2025.8.0-kinel.2 released at this time ---
--- 2025.8.0-kinel.1 released at this time ---

- fix(frontend): VRTL系タイムラインが withReplies なしでロードされる問題 - 2025/08/03 #243

--- 2025.7.0-kinel.1 released at this time ---
--- 2025.6.3-kinel.2 released at this time ---
--- 2025.6.3-kinel.1 released at this time ---
--- 2025.5.0-kinel.1 released at this time ---
--- 2025.4.1-kinel.3 released at this time ---

- fix(frontend): LTLが無効な場合、公式クライアント上でVSTLが利用出来なくなる問題を修正 (anatawa12#228) - 2025/05/05

--- 2025.4.1-kinel.2 released at this time ---
--- 2025.4.1-kinel.1 released at this time ---

- fix(backend): 自分のフォロワー限定投稿に対するリプライがぶいみみソーシャルタイムラインで見えないことが有る問題を修正 - 2025/04/30 #224
- feat(backend): VRTLのサーバーリストを Redis にキャッシュし、取得に失敗した場合はキャッシュを使用するようにしました - 2025/04/30 #223

--- 2025.4.0-kinel.1 released at this time ---
--- 2025.2.1-kinel.1 released at this time ---
--- 2025.2.0-kinel.1 released at this time ---
--- 2025.1.0-kinel.2 released at this time ---
--- 2025.1.0-kinel.1 released at this time ---

- fix(frontend): Unable to see VRTL when logged in

-- 2024.11.0-kinel.2 --
-- 2024.11.0-kinel.1 --
-- 2024.10.0-kinel.2 --
-- 2024.10.0-kinel.1 --
-- 2024.7.0-kinel.2 --

- fix(frontend): VRTL VSTLの名前が表示されないところがある問題 (anatawa12#97) - 2024/08/07
- fic(frontend): VRTL VSTLでリプライのトグルが表示されない問題 (anatawa12#92) - 2024/08/04

-- 2024.7.0-kinel.1 --

- chore(backend): VRTL参加サーバーの取得に失敗したときのリトライの間隔を短く
- feat: VRTL/VSTLに連合なし投稿を含めるかを選択可能に
  - もともとのVRTL/VSTLでは連合なし投稿が常に含まれていましたが、正しくVRTL/VSTLのノートを表現するために含めないようにできるようになりました
  - VSTLの場合、連合なし投稿を含めないようにしてもフォローしている人の連合なし投稿は表示されます
- fix(frontend): ウィジェットでVRTL/VSTLが使用できない問題を修正
- fix(backend): 自分自身に対するリプライがwithReplies = falseなVRTL/VSTLにて含まれていない問題を修正
- feat(backend): `vmimiRelayTimelineImplemented` と `disableVmimiRelayTimeline` nodeinfo に追加しました
	- これによりサードパーティクライアントがVRTLの有無を認知できるようになりました。
