# 개요

주문이 생성되면 배송 생성 메시지를 전달하고, 배송이 정상적으로 생성되었는지 확인하는 메시지가 온다.
배송이 정상적으로 생성되었을 경우, 주문의 상태를 "배송 대기"로 변경하고, 배송 생성이 실패한 경우에는 배송 생성 요청을 다시 보내게 구현했다.

# 문제점

현재 시스템에서는 배송의 운행 담당자가 비어있는 상황에서 배송 생성이 계속해서 실패하고 있습니다. 이 경우, 배송 생성 요청이 무한히 재시도되는 문제가 발생한다.

```
/**
 * 배송 생성 실패 시 재시도 요청을 한다.
 *
 * @param shippingResponseMessage 배송 생성 응답 메시지
 */
public void retryCreateShipping(ShippingResponseMessage shippingResponseMessage) {
    
    Order targetOrder = findOrderById(shippingResponseMessage.getOrderId());
    Optional<String> recipientsAddress = findRecipientAddress(targetOrder.getRecipientsId());

    StockDecrementMessage stockDecrementMessage = StockDecrementMessage.builder()
       .supplierId(targetOrder.getSupplierId())
       .build();

    processShippingRequest(targetOrder, stockDecrementMessage, recipientsAddress);
}
```