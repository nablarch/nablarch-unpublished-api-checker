# nablarch-unpublished-api-checker

 使用不許可APIチェックツール
 
 ## 概要
 
 本ツールは、Javaコーディング規約にて規定されている使用許可API以外のAPIを使用していないかチェックをするツールです。
 
 使用できるAPIを限定することにより、安全でない実装を抑制できます。

 ## ビルド

 本ツールのビルドには **JDK 11 以上** が必要です(依存する SpotBugs 4.9 以降が Java 11 形式のため)。
 生成される jar は **Java 8 形式** で、SpotBugs 4.8 以降を JDK 8 以上で動かしている環境(Nablarch 5 系・6 系のどちらのプロジェクトでも)で使用できます。

 ```sh
 mvn clean verify
 ```
