# aseawa · ゲーム開発

Unity 6 と C# で、スキルを組み合わせて戦う 3D ゲーム『**SoulSea**』を作っています。

## [SoulSea](https://github.com/aseawa/soulsea)

**飛んできた矢を、誰に、何本撃ち返すか。** 同じ二つのスキルでも、どちらを主役にするかで戦い方が変わります。

| 主スキル | 補助スキル | 戦闘で起きること |
| :--- | :--- | :--- |
| 反射 | 分裂 | 矢を1本受け止め、3方向に分裂させて最大3体の敵に撃ち返す。 |
| 分裂 | 反射 | 最大3本の矢を受け止め、すべて射手に撃ち返す。 |

Windows 版のプロトタイプでは、スキルを合成し、試し撃ちで軌道を確かめてから実戦に持ち込めます。

今こだわっているのは、矢を受け止めた瞬間と、反撃が誰に当たったかが一目でわかる演出です。カメラやエフェクトの調整用に、合成から戦闘までの操作を自動化しました。同じ場面でスクリーンショットを撮り、戦闘ログと照らし合わせることができます。

[戦闘設計ノートと実行例](https://github.com/aseawa/soulsea) · [戦闘処理の流れ](https://github.com/aseawa/soulsea/blob/main/docs/architecture.md) · [128通りの検証](https://github.com/aseawa/soulsea/blob/main/test/counter.test.mjs)

---

### English

I’m building **SoulSea**, a 3D combat game in Unity 6 and C#. Reflect followed by Split turns one incoming arrow into a counterattack against up to three enemies. Reverse the order and you can send up to three arrows back at a single archer.

The Windows prototype lets you combine skills and try them out before battle. I use scripted previews, screenshots and combat logs to fine-tune the camera and effects so players can see where each hit lands.

[Explore the combat model and run the examples](https://github.com/aseawa/soulsea/blob/main/docs/english.md)
