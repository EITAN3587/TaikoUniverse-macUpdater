# TaikoUniverse-macUpdater

TaikoUniverseのMac版を配布し、ゲーム内アップデーターに更新を届けるためのリポジトリです。

## 1. Unityでバージョンを上げてビルドする

1. Unityで `Edit → Project Settings → Player` を開き、上部の **Version** を更新します。たとえば `0.7.0.1` の次なら `0.7.0.2` と入力します。この数字を基に、アップデーターが新旧を判定します。
2. タイトル画面右上の表記も変える場合は、`Assets/Scenes/Title.unity` を開きます。Hierarchyで **Version** を選び、InspectorのTextMeshProの **Text Input** を `v0.7.0.2` などに変えて、シーンを保存します。これは画面表示用の文字です。
3. `Tools → Build → macOS (.app)` でビルドします。作成された `TaikoUniverse.app` をFinderで確認します。

初めて配布するアップデーター入りのアプリがすでにビルド済みなら、そのビルドを手順2から使えます。すでに公開した版の次を出すときは、Unityの **Version** を上げてからビルドします。 [UnityのPlayer設定](https://docs.unity.com/en-us/engine/6000.6/manual/unity-editor/editor-settings-reference/comp-manager-group/class-player-settings)

## 2. ターミナルで配布用ファイルを作る

1. Macで `⌘ + Space` を押し、「ターミナル」と検索して開きます。
2. 次を貼り付け、Returnを押します。プロジェクトの場所が違う場合は、そのフォルダのパスに置き換えます。

   ```sh
   cd /Users/eitan/TaikoUniverse
   ```

3. `/usr/bin/python3 tools/macos-updater/manage.py package` と入力し、末尾に半角スペースを入れます。**まだReturnは押しません。** Finderからビルドした `TaikoUniverse.app` をターミナルへドラッグし、半角スペースと新しい出力先フォルダを追記してからReturnを押します。次は `0.7.0.2` の例です。

   ```sh
   /usr/bin/python3 tools/macos-updater/manage.py package "/path/to/TaikoUniverse.app" build/macos-release-v0.7.0.2
   ```

4. ターミナルに表示されたタグを控えます。出力先のフォルダを開くには、同じターミナルで `open build/macos-release-v0.7.0.2` を実行します。中に **`TaikoUniverse-macOS-v0.7.0.2.zip`** と **`macos-appcast.xml`** が生成されます。

この操作は初回設定を済ませたMacで行います。更新の署名には、初回設定時にキーチェーンへ保存した鍵を使います。

## 3. GitHubでReleaseを作成する

1. [Releases](https://github.com/EITAN3587/TaikoUniverse-macUpdater/releases) を開き、**Draft a new release** を押します。初回は **Create a new release** と表示される場合もあります。
2. **Choose a tag** に手順2で控えたタグを入力します。初回のアプリが `0.7.0.1` なら **`v0.7.0.1`** です。候補の **Create new tag** を選び、**Target** は `main` にします。
   **Choose a tag の値は、ターミナルに表示されたタグと完全に一致させてください。** `TaikoUniverse_macOS_v0.7.0.2` のように接頭辞を加えると、更新一覧に記録されたZIPのURLが404になります。製品名などは Release title に入れます。
3. **Release title** に `TaikoUniverse macOS v0.7.0.1` などの表示名を入れ、必要に応じて本文に更新内容を書きます。タイトルは自由に決められます。アップデーターが配布先を参照する際は、手順2で控えたタグを使います。
4. 添付欄に、手順2で生成した **ZIPと `macos-appcast.xml` の両方**をドラッグし、アップロードの完了を待ちます。
5. 安定版として **Set as the latest release** を選び、**Publish release** を押します。 [GitHubのRelease作成手順](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release)

## 4. 更新を確認する

アップデーター入りの初回版は、一度だけ手動でインストールします。ZIPを展開したら、Finderで `TaikoUniverse.app` を「アプリケーション」へ移動し、移動先から起動します。ダウンロード直後の場所で起動すると、macOSの読み取り専用の一時領域から実行され、更新案内が出ない場合があります。 [Sparkleの配布ガイド](https://sparkle-project.org/documentation/#4-distributing-your-app)

次の版を公開したら、**手元に残しておいた旧版**を起動し、タイトル画面に更新案内が出るか確認します。更新を選んだ後は、再起動して新しい版になり、設定が引き継がれていることを確認します。
