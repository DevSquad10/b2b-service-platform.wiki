## 1. HUB-TO-HUB RELAY 알고리즘 성능 최적화

### 문제 상황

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

-단순 리스트 방식에서 우선순위 큐를 이용하여 o(n^2) -> o (n log n)으로 시간 복잡도 개선

-전체 그래프가 아닌 현재 필요한 연결 정보만 처리하여 메모리 효율성 향상

## 2. 전략 패턴을 적용한 구조적 개선

### 여러 알고리즘을 동적으로 선택할 수 있는 전략 패턴을 적용하였습니다. 

- 서비스 클래스에서 전략 객체를 주입받고, 요청에 따라 적절한 전략을 선택하는 방식으로 변경했습니다.
- 외부 API 호출횟수를 줄이고 외부 의존성을 분리하였습니다.

```
@Service
@RequiredArgsConstructor
public class P2PRouteCalculateStrategy implements HubRouteCalculateStrategy {
    private final NaverDirections5Client naverClient;
    
    @Override
    public RouteCalculationResult calculateRoute(Hub departureHub, Hub destinationHub) {
        // P2P 알고리즘 구현...
    }
    
    @Override
    public RouteCalculationResult calculateRouteWithApi(Hub departureHub, Hub destinationHub) {
        // P2P API 호출 구현...
    }
}
```

### 개선 후 이점

- 코드 모듈화: 각 전략이 독립적인 클래스로 분리되어 관리 용이성 향상
- 확장성: 새로운 계산 전략을 기존 코드 수정 없이 추가 가능
- 테스트 용이성: 각 전략을 독립적으로 테스트 가능


## 3. 캐싱 무효화 이슈

### 문제 상황
허브 정보가 업데이트된 후에도 캐시된 오래된 데이터가 반환되어 경로 계산 결과가 잘못되는 일관성 문제가 발생했습니다.

### 원인 분석

캐시 업데이트 방식의 문제:

- 허브 업데이트 시 hubCache의 특정 엔트리만 갱신하고, 관련 검색 캐시는 별도의 메서드로 전체 무효화하여 타이밍 이슈 발생
- 트랜잭션 경계가 불명확하여 캐시 갱신과 데이터베이스 업데이트 간 일관성 보장이 어려움


### 문제 해결 과정
- Spring의 선언적 캐싱 기능을 최대한 활용하여 캐시 관리 일관성 향상
- @Caching 어노테이션을 통해 여러 캐시 작업을 원자적으로 처리
