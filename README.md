# kanta.github.io
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Suno 楽曲プレイヤー埋め込み（レスポンシブ対応）</title>
    <style>
      /* ベーシックなリセット */
      *, *::before, *::after { box-sizing: border-box; }
      body {
        margin: 0;
        font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Hiragino Kaku Gothic ProN",
                     "Noto Sans JP", "Yu Gothic UI", "Meiryo", sans-serif;
        line-height: 1.6;
        color: #222;
        background: #fafafa;
      }

      .container {
        max-width: 860px;
        padding: 24px 16px 56px;
        margin: 0 auto;
      }

      header h1 {
        margin: 0 0 8px;
        font-size: 1.5rem;
      }
      header p {
        margin: 0 0 20px;
        color: #555;
      }

      /* 埋め込みラッパー: 横幅に応じて伸縮し、高さは比率で確保 */
      .embed-wrap {
        position: relative;
        width: 100%;
        /* Sunoのデフォルトは 760 x 240（約 3.167:1）。高さは幅の31.5%前後に設定 */
        padding-top: 31.6%;
        background: #fff;
        border: 1px solid #e5e7eb;
        border-radius: 12px;
        overflow: hidden;
      }

      .embed-wrap iframe,
      .embed-wrap .embed-fallback {
        position: absolute;
        inset: 0;
        width: 100%;
        height: 100%;
        border: 0;
        border-radius: 12px;
      }

      /* フォールバックリンクの見た目（iframe不可環境向け） */
      .embed-fallback {
        display: grid;
        place-items: center;
        padding: 16px;
        text-align: center;
        background: linear-gradient(180deg, #111827 0%, #1f2937 100%);
        color: #e5e7eb;
      }
      .embed-fallback a {
        color: #60a5fa;
        text-decoration: underline;
      }

      /* 補助情報 */
      .note {
        font-size: 0.95rem;
        color: #444;
        background: #fff;
        border: 1px solid #e5e7eb;
        border-radius: 8px;
        padding: 12px 14px;
        margin-top: 16px;
      }

      code {
        background: #f3f4f6;
        padding: 2px 6px;
        border-radius: 4px;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <header>
        <h1>Suno 楽曲プレイヤーの埋め込み</h1>
        <p>以下は、Sunoの楽曲をレスポンシブに埋め込むためのHTML例です。</p>
      </header>

      <section aria-labelledby="player-title">
        <h2 id="player-title" style="position:absolute;left:-9999px;">Suno プレイヤー</h2>

        <div class="embed-wrap" role="region" aria-label="Suno 楽曲プレイヤー">
          <iframe
            src="https://suno.com/embed/e38807e1-08f2-405c-9d3b-c9ca49228d9f"
            title="Suno 楽曲プレイヤー"
            allow="autoplay; encrypted-media; fullscreen"
            allowfullscreen
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade">
          </iframe>

          <!-- iframe がブロックされた場合のフォールバック -->
          <div class="embed-fallback" aria-hidden="true">
            <p>
              ブラウザで埋め込みが無効になっている可能性があります。<br />
              楽曲は <a href="https://suno.com/song/e38807e1-08f2-405c-9d3b-c9ca49228d9f" target="_blank" rel="noopener noreferrer">
              Suno のページ</a> で再生できます。
            </p>
          </div>
        </div>

        <div class="note">
          ヒント:
          <ul>
            <li>このボックスは横幅に合わせて高さが自動調整されます（擬似アスペクト比）。</li>
            <li>プレイヤーの見た目の余白や角丸は <code>.embed-wrap</code> のCSSで変更できます。</li>
            <li>複数の楽曲を並べる場合は、この <code>.embed-wrap</code> を曲ごとに複製してください。</li>
          </ul>
        </div>
      </section>
    </div>
  </body>
</html>
