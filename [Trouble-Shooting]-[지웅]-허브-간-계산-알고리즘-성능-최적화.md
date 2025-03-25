### 문제 상황
---

HUB-TO-HUB RELAY 방식에서 발생한 문제

허브 간 연결 정보를 단순 리스트로 구현한 다익스트라 알고리즘이 O(n²) 시간 복잡도로 동작하여 허브 확장시 성능 저하의 문제 가능성 발생

### 원인 분석

**개선 전 코드**

비효율적인 최소 거리 노드 탐색: 모든 노드를 순회하며 최소 거리 노드를 찾는 O(n) 연산이 매 반복마다 수행되었습니다.

```
List<UUID> remainingNodes = new ArrayList<>(distances.keySet());
    while (!remainingNodes.isEmpty()) {
        // 최소 거리 노드 찾기 (O(n) 시간 소요)
        UUID current = null;
        double minDist = Double.MAX_VALUE;
        for (UUID nodeId : remainingNodes) {
            if (distances.get(nodeId) < minDist) {
                minDist = distances.get(nodeId);
                current = nodeId;
            }
        }
```

**개선 후 코드**
```
// 우선순위 큐 설정 (거리가 가장 짧은 노드부터 처리)
PriorityQueue<UUID> pq = new PriorityQueue<>(
  Comparator.comparingDouble(distances::get)
);
pq.add(departureHub.getId());
```

-단순 리스트 방식에서 우선순위 큐를 이용하여 o(n^2) -> o(n log n)으로 시간 복잡도 개선
-전체 그래프가 아닌 현재 필요한 연결 정보만 처리하여 메모리 효율성 향상