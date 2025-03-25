### 원인
---

HUB-TO-HUB RELAY 방식에서 발생한 문제

허브 간 연결 정보를 전부 메모리에 로드하고 단순 리스트로 구현한 다익스트라 알고리즘이 O(n²) 시간 복잡도로 동작하여 허브 확장시 성능 저하의 문제 가능성 발생


**개선 전 코드**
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