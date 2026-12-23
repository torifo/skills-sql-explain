[English](#english) | [日本語](#日本語)

---

## English

### skills-sql-explain

> Analyzes EXPLAIN/EXPLAIN ANALYZE output and proposes specific query optimizations

A [Claude Code](https://claude.ai/code) skill that reads query plans and identifies bottlenecks — full scans, N+1 patterns, missing indexes, type mismatches — then proposes targeted fixes.

#### Install

```bash
git clone https://github.com/torifo/skills-sql-explain /tmp/skills-sql-explain
cp -r /tmp/skills-sql-explain/sql-explain ~/.claude/skills/
```

#### Usage

Use when a query is slow in production, during performance tuning, or before adding indexes.

**What it analyzes:**
- Access type (ALL = full scan, index, ref, etc.)
- Rows examined vs rows returned
- Key usage and index effectiveness
- Temporary tables and filesort

**Output:**
```
Bottleneck: full table scan on orders (1.2M rows)
  Missing index on: orders.user_id
  Fix: CREATE INDEX idx_orders_user_id ON orders(user_id);
  Expected improvement: rows examined 1.2M → ~50
```

#### Related Skills

- [skills-mongo-pattern](https://github.com/torifo/skills-mongo-pattern) — schema design for MongoDB with similar access-pattern thinking

---

## 日本語

### skills-sql-explain

> EXPLAINの出力を解析し具体的なクエリ最適化を提案する

[Claude Code](https://claude.ai/code) のスキル。クエリプランを読み込み、フルスキャン・N+1パターン・インデックス欠如・型の不一致などのボトルネックを特定し、ピンポイントの修正を提案します。

#### インストール

```bash
git clone https://github.com/torifo/skills-sql-explain /tmp/skills-sql-explain
cp -r /tmp/skills-sql-explain/sql-explain ~/.claude/skills/
```

#### 使い方

本番でクエリが遅いとき、パフォーマンスチューニング中、インデックス追加前に使います。

**分析対象:**
- アクセスタイプ（ALL=フルスキャン、index、refなど）
- 検査行数と返却行数
- キーの使用状況とインデックスの有効性
- 一時テーブルとfilesort

#### 関連スキル

- [skills-mongo-pattern](https://github.com/torifo/skills-mongo-pattern) — 同様のアクセスパターン思考でMongoDBのスキーマ設計を行う

---

## License / ライセンス

[MIT](LICENSE) © 2026 torifo
