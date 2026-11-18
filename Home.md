# ShinEraTenseiP 同期アプリ Wiki

era バリアント「[ShinEraTenseiP](https://gitgud.io/bazzile/eramegaten_p)」の
**本体・口上の取得 → ゲームフォルダへの同期** を、ボタン一つで行う Windows 用アプリです。

![メイン画面](https://raw.githubusercontent.com/wiki/BluishCat/shin-era-tensei-p-sync/images/main.png)

> [!NOTE]
> 非公式ツールです。ShinEraTenseiP の作者・開発者とは関係ありません。
> 不具合や要望は [Issues](https://github.com/BluishCat/shin-era-tensei-p-sync/issues) へお願いします（本体側には問い合わせないでください）。

## 目次

| ページ | 内容 |
|---|---|
| [[インストールとアプリの更新]] | 必要なもの、導入、初回の流れ、今あるゲームフォルダを使うとき、アプリ自体の更新 |
| [[画面と使い方]] | 画面の各部分、ボタンの働き、ログの見かた |
| [[同期のしくみ]] | 何がコピーされ、何が消え、何が守られるか |
| [[追加画像]] | 追加画像 zip の取り込み、自分で足すファイル、配布元の移転 |
| [[詳細設定]] | 取得元、保存先、git の場所、触らない場所、config.txt |
| [[よくある質問]] | 困ったときに |
| [[アンインストール]] | アプリをやめるとき |

## できること

| 機能 | 内容 |
|---|---|
| 本体・口上の取得 | gitgud の本体（`bazzile/eramegaten_p`）と口上まとめ（`bazzile/eramegatenpKOJO`）を取得します。Git for Windows があれば前回からの差分だけを取得します |
| 同期 | ゲームフォルダを「本体 → 口上 → 追加ファイル」を重ねた中身にそろえます。セーブや設定などは触りません |
| 追加画像の取り込み | 別配布の追加画像 zip を「追加ファイル」に取り込みます（ウィンドウへのドロップでも可） |
| ゲーム側に置いたファイルを残す | ゲームフォルダに直接置いたファイルや `Data\resources` の画像が同期で消えそうなときは、一覧から残すものを選べます（追加ファイルに取り込みます）。配布元で消えた ERB などは聞かずに退避します |
| まとめて更新 | 取得と同期を順に行い、必要ならそのままゲームを起動します |
| 退避 | 同期で消したファイルは捨てずに、直近 10 回分を退避しておきます |
| アプリ自体の更新 | 起動時に新しい版を確認し、更新内容を見せて「更新して再起動」できます |

## リンク

- [最新版のダウンロード（Releases）](https://github.com/BluishCat/shin-era-tensei-p-sync/releases/latest)
- [不具合の報告・要望（Issues）](https://github.com/BluishCat/shin-era-tensei-p-sync/issues)
- [ShinEraTenseiP 本体（gitgud）](https://gitgud.io/bazzile/eramegaten_p)・[口上まとめ（gitgud）](https://gitgud.io/bazzile/eramegatenpKOJO)
