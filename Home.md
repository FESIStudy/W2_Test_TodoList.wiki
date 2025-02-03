<html>
<body>

<br/>


<!--StartFragment--><h2>1. 테스트 코드란?</h2><p>테스트 코드(Test Code)는 소프트웨어의 특정 기능이 기대한 대로 작동하는지 자동으로 검증하는 코드입니다. 개발자가 기능을 직접 실행해 확인하는 수동 테스트와 달리, 테스트 코드를 작성해두면 코드 변경이 있을 때마다 자동으로 검증할 수 있습니다.</p> <br/> <br/><h2>2. 왜 테스트 코드가 필요한가?</h2><h3>1.  유지보수성 향상</h3><ul><li>코드 변경 시 기존 기능이 정상 작동하는지 검증 가능</li><li>리팩토링을 안심하고 진행할 수 있음</li></ul><h3>2.  버그 방지</h3><ul><li>개발 초기에 버그를 발견할 수 있어 수정 비용 절감</li><li>예외 케이스를 미리 검증해 예측하지 못한 오류 방지</li></ul><h3>3.  개발 속도 향상</h3><ul><li>반복적인 수동 테스트를 줄여 개발 생산성 증가</li><li>CI/CD(지속적 통합/배포) 과정에서 자동화된 테스트 수행 가능</li></ul><h3>4.  문서화 역할</h3><ul><li>코드의 의도를 명확하게 전달하며 새로운 개발자가 기능을 빠르게 이해하는 데 도움</li></ul> <br/> <br/><h2>3. 좋은 테스트 코드란?</h2><p>좋은 테스트 코드는 유지보수성이 높고, 코드 변경에도 쉽게 깨지지 않는 특징을 가집니다.</p><h3> <strong>좋은 테스트 코드의 조건</strong></h3><ol><li><strong>독립적</strong><ul><li>하나의 테스트가 실패해도 다른 테스트에는 영향을 주지 않아야 함</li></ul></li><li><strong>명확성</strong><ul><li>테스트의 목적이 분명해야 하며, 가독성이 좋아야 함</li></ul></li><li><strong>재현 가능성</strong><ul><li>언제, 어디서 실행하든 동일한 결과를 보장해야 함</li></ul></li><li><strong>속도</strong><ul><li>테스트 실행 속도가 느리면 생산성이 저하되므로 빠르게 실행되어야 함</li></ul></li></ul></li></ol><p><br/><br/> <strong>대표적인 테스트 기법</strong></p><ul><li><strong>단위 테스트(Unit Test)</strong>: 함수, 모듈 단위의 작은 코드 블록을 테스트</li><li><strong>통합 테스트(Integration Test)</strong>: 여러 모듈이 결합될 때 정상적으로 동작하는지 확인</li><li><strong>E2E 테스트(End-to-End Test)</strong>: 사용자 관점에서 전체 애플리케이션의 흐름을 테스트</li></ul> <br/> <br/><h2>4. Jest와 React Testing Library(RTL) 비교</h2><h3>📌 Jest</h3><ul><li><strong>페이스북(Facebook)이 개발한 JS 테스트 프레임워크</strong></li><li>Node.js 및 프론트엔드에서 모두 사용 가능</li><li>기본적으로 단위 테스트와 스냅샷 테스트 지원</li><li>가짜(mock) 함수 및 비동기 코드 테스트 기능 제공</li></ul><h3>📌 React Testing Library(RTL)</h3><ul><li>React 컴포넌트를 테스트하는 도구</li><li><strong>사용자 중심의 테스트(User-centric Testing)를 지향</strong></li><li>DOM 요소를 직접 조작하며, 실제 사용자의 인터랙션을 시뮬레이션</li><li>Jest와 함께 사용되는 경우가 많음</li></ul><p><br/> 
<p> <strong>언제 사용할까?</strong></p><ul><li><strong>Jest</strong> → 함수 단위의 로직 검증, API 요청 테스트</li><li><strong>RTL</strong> → React 컴포넌트의 렌더링 및 사용자 이벤트 테스트</li></ul> <br/> <br/><h2>
<h3>

</body>
</html>
