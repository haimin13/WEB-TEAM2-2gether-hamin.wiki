<html><head></head><body><h1>고민 배경</h1>
<p>26.07.24</p>
<p>입찰이 발생할 때마다 여러 사용자의 전자지갑 금액을 어떻게 다룰지 결정해야 했다.
초기 설계는 입찰 시점에 입찰자의 전자지갑 잔액을 실제로 차감하고, 그 내역을 포인트 사용 이력(<code>point_records</code>)에 남기는 방식이었다.</p>
<p>하지만 경매는 상회 입찰이 반복적으로 일어나는 구조이기 때문에, 입찰마다 여러 사용자의 잔액을 직접 조작하는 방식은 트랜잭션 경합과 동결 금액 계산 비용 문제를 유발했다.</p>
<h1>요구사항</h1>
<ul>
<li>입찰 시 (배송비 + 입찰가)만큼의 금액을 동결(hold)할 수 있어야 한다.</li>
<li>상회 입찰로 밀려나 재입찰을 포기하면 동결 금액을 즉시 복구할 수 있어야 한다.</li>
<li>사용자에게 현재 동결 중인 금액을 빠르게 보여줄 수 있어야 한다.</li>
<li>낙찰 확정 시점에만 실제 잔액 이동이 일어나야 한다.</li>
<li>여러 사용자의 잔액을 하나의 트랜잭션에서 동시에 조작하지 않아야 한다.</li>
</ul>
<h1>선택지</h1>
<h2>선택지 1 — 입찰 시 전자지갑 실제 차감 + 포인트 사용 이력 기록 (기존 방식)</h2>
<p>입찰이 성립하면 입찰자의 <code>wallet.balance</code>를 즉시 차감하고, 상회 입찰로 밀려난 이전 최고 입찰자의 잔액을 복구한다. 모든 변동은 <code>point_records</code>에 기록한다.</p>
<ul>
<li>한 번의 입찰 트랜잭션 안에서 신규 입찰자 차감과 이전 입찰자 복구가 함께 일어난다.</li>
<li>현재 동결 금액을 알려면 <code>point_records</code>에서 hold 성격의 레코드를 합산(sum)해야 한다.</li>
</ul>
<h2>선택지 2 — <code>wallet_holds</code> 테이블로 동결 관리 (개선 방식)</h2>
<p>입찰 시 실제 잔액을 건드리지 않고 <code>wallet_holds</code>에 동결 레코드를 생성한다. 실제 <code>wallet</code> 값 조작은 낙찰 확정 시점에만 수행한다.</p>
<ul>
<li><code>wallet</code>에 <code>held_amount</code> 컬럼을 두어 동결 총액을 별도로 관리한다.</li>
<li>동결이 풀리면 <code>wallet_holds</code> 레코드를 삭제하지 않고 상태값(status) 컬럼을 변경한다. 실제 삭제는 배치로 처리한다.</li>
</ul>
<h1>비교</h1>

항목 | 선택지 1 (실제 차감) | 선택지 2 (wallet_holds)
-- | -- | --
입찰 시 잔액 조작 | 신규 차감 + 이전 복구 동시 처리 | 잔액 미변경, hold 레코드만 생성
트랜잭션 경합 | 여러 사용자 wallet을 한 트랜잭션에서 lock | hold 레코드 단위로 분리, 경합 완화
동결 금액 조회 | point_records sum 필요 | wallet.held_amount 즉시 조회
실제 잔액 이동 시점 | 입찰마다 발생 | 낙찰 확정 시점에만 발생
이력 정리 | 즉시 삭제/복구 | 상태값 변경 후 배치 삭제


<h1>최종 결정</h1>
<p>선택지 2를 채택한다.</p>
<ul>
<li><code>wallet_holds</code> 테이블을 추가한다.</li>
<li><code>wallet</code> 값은 낙찰 확정 시점에만 조작한다.</li>
<li><code>wallet</code>에 <code>held_amount</code> 컬럼을 추가하여 동결 총액을 별도로 유지하고, sum 계산을 제거한다.</li>
<li>동결이 풀리면 <code>wallet_holds</code> 레코드를 삭제하지 않고 상태값 컬럼을 변경하며, 실제 삭제는 배치로 처리한다.</li>
</ul>
<h1>결정 이유</h1>
<ul>
<li>입찰 시점에 여러 사용자의 <code>wallet</code>을 한 트랜잭션에서 lock 하던 구조를 제거하여 동시 입찰 경합을 줄였다.</li>
<li>동결 금액을 <code>point_records</code> 합산으로 계산하던 비용을 <code>held_amount</code> 컬럼 조회로 대체하여 조회 성능을 개선했다.</li>
<li>실제 잔액 이동을 낙찰 확정 시점으로 한정하여 입찰 중 잦은 잔액 변동을 없앴다.</li>
<li>동결 해제 시 즉시 삭제 대신 상태값 변경을 사용하여 이력을 보존하고, 삭제 부하를 배치로 분산했다.</li>
</ul>
<h1>예상되는 단점</h1>
<ul>
<li><code>wallet.held_amount</code>와 <code>wallet_holds</code>의 합계가 어긋나지 않도록 정합성 관리가 필요하다.</li>
<li>상태값만 변경하고 배치 삭제를 하므로, 정리 배치가 지연되면 <code>wallet_holds</code> 테이블이 커질 수 있다.</li>
<li>동결/복구 로직이 hold 레코드와 <code>held_amount</code> 두 곳을 함께 갱신해야 하므로 갱신 누락 시 불일치가 발생할 수 있다.</li>
</ul>
<h1>추후 개선 방향</h1>
<ul>
<li><code>held_amount</code>와 <code>wallet_holds</code> 합계를 주기적으로 대조하는 정합성 검증 배치를 추가한다.</li>
<li>완료 상태의 hold 레코드에 대한 배치 삭제 주기와 보관 기간 정책을 정한다.</li>
<li>동결/복구 처리를 하나의 서비스 계층으로 캡슐화하여 갱신 누락 가능성을 줄인다.</li>
</ul>
<h1>참고 자료</h1>
<ul>
<li></li>
</ul></body></html>