# チケット 36: 燃焼負荷連携と多段排気共鳴・吸気脈動による音質向上

## 目標

スロットル全開時とパーシャル／アイドリング時の音の迫力・音色差を明確にし、単調なパルス感やこもり感を軽減して、より立体的で現実的なエンジン音へ改善する。

## 調査根拠

DSP および Worklet 統合の調査により、以下の音質上のボトルネックが判明している。

1. **燃焼負荷が DSP に伝わっていない**: `src/audio/worklets/engine-audio-processor.ts` L150 において `this.normalizedLoad[frame] = frameLoadTorque / MAX_LOAD_TORQUE_NM` となっており、ダイナモ負荷スライダーのみを参照している。通常の走行・空ぶかしでは `frameLoadTorque` が 0 のため、`SingleCylinderPulseDsp` と `IntakePathDsp` に渡される `load` が常に 0 となり、スロットルを全開にしても最小振幅（`0.12`）・最小パルス幅（`2.5 ms`）の痩せた音しか鳴らない。
2. **排気共鳴が単一ピーク**: `src/audio/dsp/exhaust-resonator.ts` は 2次バンドパスフィルター 1段のみで構成されており、実際の排気管が持つ複数次数の気柱共鳴（奇数次倍音や胴鳴り）や音の抜け感が不足している。
3. **過剰な DC ブロッカー直列とサチュレーション**: `src/audio/dsp/single-cylinder-pulse.ts` の `protectSample` 内で 18 Hz ハイパスが 3段直列（54 Hz 相当のロールオフ）になっており低域の太さが削られやすい。また、高い内部ゲイン（`outputGain = 20`, `OUTPUT_MAKEUP_GAIN = 5`）によりダイナミックレンジが潰れやすい。
4. **吸気音の脈動不足**: `src/audio/dsp/intake-path.ts` は定常ホワイトノイズに固定 Q=1 バンドパスをかける構造であり、回転数・気筒燃焼タイミングと連動した吸気脈動（スロットル開時の「グォッ」という吸い込み感）が弱い。

## 範囲 / 非対象

- 範囲:
  - `engine-audio-processor.ts` における `normalizedLoad` 算出の見直し（実効スロットル開度、燃焼トルク割合、ダイナモ／ドライブトレイン負荷を合成した実燃焼負荷の算出）。
  - `ExhaustResonatorDsp` のマルチモード共鳴化（基本共鳴 + 2次/3次共鳴モードまたはローパス/シェルフの組み合わせによる管鳴り・倍音感の強化）。
  - `SingleCylinderPulseDsp` の DC ブロッカー構成とゲインステージングの最適化（低域の豊かさとクリップ保護の両立）。
  - `IntakePathDsp` への回転数／スロットル連動の吸気脈動エンベロープ導入。
  - オフライン DSP テストおよびスペクトル／ピーク／DC オフセット回帰テストの更新。
- 非対象:
  - 録音サンプルやウェーブテーブルの再生（プロシージャル合成原則の維持）、Web Audio への DSP 直接依存、外部エフェクト（空間リバーブ等）の追加。

## 実装契約と想定ファイル

- `src/audio/worklets/engine-audio-processor.ts`:
  - `normalizedLoad[frame]` に `effectiveThrottle` およびドライブトレイン／ダイナモ負荷（クランプ済み `[0, 1]`）を反映させ、空ぶかし・全開加速・高負荷登坂で燃焼パルスと吸気音がダイナミックに変化するようにする。
- `src/audio/dsp/exhaust-resonator.ts`:
  - 既存の 1次共鳴（`343 / (4 * pipeLengthM)`）に加え、排気管の倍音共鳴モード（例: 3倍音付近の減衰付き共鳴、または低域胴鳴り＋高域減衰のマルチセクション）を固定アロケーションで実装する。すべての共振周波数は `0.45 * Nyquist` 以下に安全クランプする。
- `src/audio/dsp/single-cylinder-pulse.ts`:
  - 音質・低域バランスを改善しつつ、DC オフセット基準・出力保護（`[-1, 1]` クリップ防止）・44.1 / 48 kHz 両対応・固定容量を維持する。
- `src/audio/dsp/intake-path.ts`:
  - 必要に応じて角速度またはスロットル急開に応じた吸気脈動変調を受け取れるオプションを追加し、後方互換（既存呼び出し）を保つ。
- テスト（`tests/audio/dsp/*.test.ts`, `tests/audio/engine-audio-processor.test.ts`）:
  - スロットル 0% と 100% で燃焼音のスペクトル／RMS・パルス幅に明確な差が出ることの自動検証。
  - 排気共鳴フィルターが複数周波数帯に自然な共鳴ピークを持ち、かつ発散・DC残留・エイリアシング悪化を起こさないことの検証。
  - ブロック処理予算（`BlockBudgetMeter`）超過がないことの検証。

## 受け入れ基準

- スロットル開度や車両負荷の変化に応じて、燃焼音・吸気音の太さ・音色・音圧が明確に変化することが自動音声指標（RMS・スペクトル重心等）で確認できる。
- 排気共鳴・プロテクション改善後も、全プリセット（1〜8気筒、2/4ストローク、高回転域）および 44.1 / 48 kHz で `NaN` / `Infinity`・DC 残留・クリッピング・ブロック予算超過が発生しない。
- 既存の `make check`、`make test`、`make e2e`、`make ci` がすべて成功する。

## 依存関係

18（`m4-sound-quality-review`）、24（`drivetrain-load-and-gear`）。実装開始前に依存 report の verified と `origin/main` への merge を確認する。

## 計画参照

実装計画 §5、§6、§8、§11。

## Docker 検証

既存の `make check`、`make test`、`make e2e`、`make ci` を使用する。

## 完了報告と手動証跡

`reports/036.md` に変更契約、同条件比較の音声指標（スロットル 0% vs 100%、旧 vs 新スペクトル比較等）、レビューと修正を記録する。実機聴感確認は任意とし、実施範囲のみ記載する。
