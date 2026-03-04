# 트라이 (Trie)

## 한 줄 정의

문자열의 접두사(prefix)를 공유하는 노드를 트리로 구성하여, 문자열 삽입/검색을 O(m) — m은 문자열 길이 — 에 처리하는 특화 트리 자료구조.

---

## 핵심 개념

### 구조 원리

해시맵이나 배열로 문자열을 저장하면 검색 시 문자열 전체를 비교해야 한다.
트라이는 글자 하나하나를 노드로 분리하여, 공통 접두사를 가진 문자열이 같은 경로를 공유한다.

```
삽입 단어: "car", "cat", "card", "care", "bat"

        [root]
        /    \
      [c]    [b]
       |      |
      [a]    [a]
      / \     |
    [r] [t*] [t*]
    / \
  [d*] [e*]

* = 단어 끝 (is_end = True)

"car"  -> root -> c -> a -> r        (r에 is_end=True 추가)
"cat"  -> root -> c -> a -> t*
"card" -> root -> c -> a -> r -> d*
"care" -> root -> c -> a -> r -> e*
"bat"  -> root -> b -> a -> t*
```

### 노드 구조

```
TrieNode:
  children: dict[char -> TrieNode]  또는  children[26] 배열
  is_end: bool                       이 노드에서 단어가 끝나는가

예) "ca" prefix 상태에서 노드 a:
  a.children = { 'r': TrieNode, 't': TrieNode }
  a.is_end   = False   <- "ca" 자체는 단어가 아님
```

### 접두사 검색 흐름

```
search("car") 흐름:

root
 |
 c   <- children['c'] 존재? YES -> 이동
 |
 a   <- children['a'] 존재? YES -> 이동
 |
 r   <- children['r'] 존재? YES -> 이동
      is_end == True? YES -> "car" 존재 확인
```

---

## 시간 복잡도

| 연산              | 시간     | 설명                             |
|-------------------|----------|----------------------------------|
| 삽입 (insert)     | O(m)     | m = 삽입할 문자열의 길이         |
| 검색 (search)     | O(m)     | 글자 수만큼 노드 탐색            |
| 접두사 확인 (startsWith) | O(m) | 중간 노드까지만 탐색          |
| 공간 복잡도       | O(N * m) | N = 총 단어 수, m = 평균 길이    |

> 핵심: 문자열 길이에만 비례하며, 저장된 단어 수에 무관하다.
> 해시맵 O(m) 검색과 동일하지만 접두사 일치 쿼리에서 트라이가 압도적으로 유리하다.

---

## 실전 사용처

| 사용처              | 설명                                                    |
|---------------------|---------------------------------------------------------|
| 자동완성 (Autocomplete) | 검색창에서 입력 중인 접두사로 후보 단어 목록 반환   |
| 사전 검색 (Dictionary) | 단어 존재 여부를 빠르게 확인                         |
| IP 라우팅 (Longest prefix match) | 네트워크 라우터에서 IP 주소 매칭           |
| 맞춤법 검사 (Spell check) | 입력 단어가 사전에 있는지 즉시 판별               |
| 문자열 압축         | 공통 접두사를 공유해 중복 저장 제거                     |

---

## 구현 예시 (Python)

```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, "TrieNode"] = {}
        self.is_end: bool = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        """단어를 트라이에 삽입. O(m)"""
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        """단어가 정확히 존재하는지 확인. O(m)"""
        node = self._traverse(word)
        return node is not None and node.is_end

    def starts_with(self, prefix: str) -> bool:
        """해당 접두사로 시작하는 단어가 있는지 확인. O(m)"""
        return self._traverse(prefix) is not None

    def autocomplete(self, prefix: str) -> list[str]:
        """접두사로 시작하는 모든 단어 반환."""
        node = self._traverse(prefix)
        if node is None:
            return []
        results: list[str] = []
        self._dfs(node, prefix, results)
        return results

    # --- 내부 헬퍼 ---

    def _traverse(self, text: str) -> TrieNode | None:
        """text 경로를 따라 노드를 반환. 없으면 None."""
        node = self.root
        for char in text:
            if char not in node.children:
                return None
            node = node.children[char]
        return node

    def _dfs(self, node: TrieNode, current: str, results: list[str]) -> None:
        """현재 노드부터 DFS로 모든 완성 단어를 수집."""
        if node.is_end:
            results.append(current)
        for char, child in node.children.items():
            self._dfs(child, current + char, results)


# --- 사용 예시 ---
if __name__ == "__main__":
    trie = Trie()
    for word in ["car", "cat", "card", "care", "bat"]:
        trie.insert(word)

    print(trie.search("car"))        # True
    print(trie.search("ca"))         # False  (단어로 끝나지 않음)
    print(trie.starts_with("ca"))    # True
    print(trie.autocomplete("car"))  # ['car', 'card', 'care']
    print(trie.autocomplete("ba"))   # ['bat']
```

---

## 면접 포인트

**Q1. 트라이와 해시맵(HashMap)의 차이는?**
- 해시맵은 정확한 키 일치(exact match)에 최적화, 트라이는 접두사 일치(prefix match)에 최적화.
- 해시맵으로 "car"로 시작하는 단어 전체를 찾으려면 모든 키를 순회해야 하지만(O(N*m)), 트라이는 접두사 노드 이후 DFS만 수행하면 된다.

**Q2. 트라이의 공간 비효율 문제와 해결책은?**
- 알파벳 기준 각 노드가 26개 포인터를 가지면 메모리 낭비가 심하다.
- 해결: `dict` 사용(실제 존재하는 자식만 저장), 또는 압축 트라이(Compressed Trie / Radix Tree)로 단일 자식 노드를 하나의 엣지로 병합.

**Q3. 삭제(delete) 연산은 어떻게 구현하는가?**
- `is_end = False` 처리 후, 자식이 없는 빈 노드를 역방향으로 정리(pruning).
- 재귀 방식으로 구현하는 것이 자연스럽다.

**Q4. 트라이가 실제로 쓰이는 곳?**
- Google 검색 자동완성, 라우터의 Longest Prefix Match(LPM), Linux 커널의 radix tree.

---

## TODO(human)

```
1. delete(word) 메서드를 직접 구현해보자.
   힌트: 재귀로 탐색하면서 is_end를 False로 만들고,
         자식이 없는 노드는 부모에서 제거한다.

2. autocomplete()에 최대 반환 개수(limit) 파라미터를 추가해보자.
   힌트: results 길이가 limit에 도달하면 DFS를 조기 종료한다.

3. 압축 트라이(Radix Tree)와 일반 트라이의 메모리 사용량을
   단어 1000개로 직접 측정해서 비교해보자.
```

> 더 공부할 개념: Radix Tree (압축 트라이), Aho-Corasick 알고리즘 (다중 패턴 문자열 매칭)
