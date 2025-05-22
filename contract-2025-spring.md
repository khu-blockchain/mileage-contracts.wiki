# Admin contract

```solidity
abstract contract Admin is Context
```

- abstract 컨트랙트라서 다른 컨트랙트에 상속해서 사용

## event

```solidity
// Admin.sol
event AddAdministrator(address indexed account);
event RemoveAdministrator(address indexed account);
```

## modifier

### onlyAdmin

`onlyAdmin` 접근 제한자가 사용된 함수는 함수 호출자(`msg.sender`)가 admin인지 확인하고 admin이 맞는경우에만 이후 함수를 실행할 수 있게합니다.

```solidity
modifier onlyAdmin() {
	require(isAdmin(_msgSender()), "caller is not the admin");
	_;
}
```

## function

### contructor

```solidity
constructor() {
    _addAdmin(_msgSender());
}
```

- 컨트랙트 생성시에 배포한 account를 어드민 집합에 추가
- factory 패턴에서는 새 컨트랙트가 배포될 때 (`CREATE2` 같은 EVM instruction으로) 생성자가 호출되지 않아서 따로 factory 컨트랙트에서 처리해줘야함

### isAdmin

```solidity
function isAdmin(address account) external view returns (bool);
```

- `account`  계정이 관리지 집합에 속해있는 계정인지 확인함 (bool)

### addAdmin

```solidity
function addAdmin(address account) external;
```

- 관리자 집합에 `account` 계정을 추가

### removeAdmin

```solidity
function removeAdmin(address account) external;
```

- 관리자 집합에서 `account` 계정을 삭제

# StudentManager contract

## Enum

### SubmissionStatus

```solidity
enum SubmissionStatus {
    Pending,
    Approved,
    Rejected
}

```

- 문서 신청 상태
- `uint8` 자료형으로 Pending, Approved, Rejected는 각각 0, 1, 2에 매핑됨

## Struct

### DocumentSubmission

```solidity
struct DocumentSubmission {
    bytes32 studentId;
    bytes32 docHash;
    uint256 createdAt;
    SubmissionStatus status;
}

```

- 학생이 제출한 문서 정보를 저장
- `studentId`: 학생 식별자
- `docHash`: 문서 해시
- `createdAt`: 생성 시간
- `status`: 제출 상태(Pending, Approved, Rejected)

### AccountChangeProposal

```solidity
struct AccountChangeProposal {
    address targetAccount;
    uint256 createdAt;
}

```

- 학생 계정 변경 요청 정보를 저장
- `targetAccount`: 변경하려는 대상 계정 주소
- `createdAt`: 요청 생성 시간

### DocumentResult

```solidity
struct DocumentResult {
    bytes32 reasonHash;
    uint256 amount;
    uint256 processedAt;
}

```

- 문서 처리 결과 정보를 저장
- `reasonHash`: 처리 이유 해시
- `amount`: 지급된 마일리지 양
- `processedAt`: 처리 시간

## Event

### DocSubmitted

```solidity
event DocSubmitted(uint256 indexed documentIndex, bytes32 indexed studentId, bytes32 docHash);
```

- 학생이 문서를 제출할 때 발생
- `documentIndex`: 문서 인덱스
- `studentId`: 학생 식별자
- `docHash`: 문서 해시

### DocApproved

```solidity
event DocApproved(uint256 indexed documentIndex, bytes32 indexed studentId, uint256 amount);

```

- 관리자가 문서를 승인할 때 발생
- `documentIndex`: 문서 인덱스
- `studentId`: 학생 식별자
- `amount`: 지급된 마일리지 양

### DocRejected

```solidity
event DocRejected(uint256 indexed documentIndex, bytes32 indexed studentId, bytes32 reasonHash);
```

- 관리자가 문서 제출을 반려할 때 발생
- `documentIndex`: 문서 인덱스
- `studentId`: 학생 식별자
- `reasonHash`: 이유 해시

### AccountChangeProposed

```solidity
event AccountChangeProposed(bytes32 indexed studentId, address indexed account, address indexed targetAccount);

```

- 학생이 계정 변경을 요청할 때 발생
- `studentId`: 학생 식별자
- `account`: 현재 계정
- `targetAccount`: 변경하려는 계정

### AccountChangeConfirmed

```solidity
event AccountChangeConfirmed(bytes32 indexed studentId, address indexed account, address indexed targetAccount);

```

- 계정 변경 요청이 확인될 때 발생
- `studentId`: 학생 식별자
- `account`: 이전 계정
- `targetAccount`: 새 계정

### AccountChanged

```solidity
event AccountChanged(bytes32 indexed studentId, address indexed account, address indexed targetAccount);

```

- 계정이 변경될 때 발생
- `studentId`: 학생 식별자
- `account`: 이전 계정
- `targetAccount`: 새 계정

### MileageBurned

```solidity
event MileageBurned(bytes32 indexed studentId, address indexed account, address indexed admin, uint256 amount);

```

- 마일리지가 소각될 때 발생
- `studentId`: 학생 식별자
- `account`: 학생 계정
- `admin`: 소각을 실행한 관리자
- `amount`: 소각된 양

### StudentRecordUpdated

```solidity
event StudentRecordUpdated(bytes32 indexed studentId, address indexed currentAccount, address indexed targetAccount);

```

- 학생 기록이 업데이트될 때 발생
- `studentId`: 학생 식별자
- `currentAccount`: 현재 계정
- `targetAccount`: 새 계정

## modifier

### onlyAdmin

```solidity
modifier onlyAdmin()

```

1. 호출자가 관리자인지 확인
2. 관리자가 아니면 오류 발생
3. 관리자이면 함수 실행

## Function

### constructor

```solidity
constructor(address mileageToken_)

```

- 컨트랙트 초기화 및 마일리지 토큰 설정
- `mileageToken_`: 마일리지 토큰 컨트랙트 주소
1. 마일리지 토큰 컨트랙트 주소 저장

### mileageToken

```solidity
function mileageToken() public view returns (address)

```

- 현재 설정된 마일리지 토큰 컨트랙트 주소 반환
1. 저장된 마일리지 토큰 컨트랙트 주소 반환

### initialize

```solidity
function initialize(address mileageToken_, address admin) external initializer

```

- 프록시 패턴에서 컨트랙트 초기화에 사용
- `mileageToken_`: 마일리지 토큰 컨트랙트 주소
- `admin`: 관리자 주소
1. 마일리지 토큰 설정
2. 관리자 추가

### changeMileageToken

```solidity
function changeMileageToken(address addr) external onlyAdmin

```

- 마일리지 토큰 컨트랙트 주소 변경
- `addr`: 새 마일리지 토큰 컨트랙트 주소

### getDocSubmission

```solidity
function getDocSubmission(uint256 index) public view returns (DocumentSubmission memory)

```

- 특정 인덱스의 문서 제출 정보 조회
- `index`: 문서 인덱스
1. 해당 인덱스의 문서 제출 정보 반환

### getDocResult

```solidity
function getDocResult(uint256 index) public view returns (DocumentResult memory)

```

- 특정 인덱스의 문서 처리 결과 조회
- `index`: 문서 인덱스
1. 해당 인덱스의 문서 처리 결과 반환

### getPendingAccountChange

```solidity
function getPendingAccountChange(bytes32 studentId) public view returns (address)

```

- 학생의 대기 중인 계정 변경 요청 주소 조회
- `studentId`: 학생 식별자
1. 해당 학생의 대기 중인 계정 변경 요청의 대상 주소 반환

### hasPendingAccountChange

```solidity
function hasPendingAccountChange(bytes32 studentId) public view returns (bool)
```

- 학생의 대기 중인 계정 변경 요청 존재 여부 확인
- `studentId`: 학생 식별자
1. 해당 학생의 대기 중인 계정 변경 요청 존재 여부 반환

### registerStudent

```solidity
function registerStudent(bytes32 studentId) external
```

- 새 학생 등록
- `studentId`: 학생 식별자
1. 학생 ID와 계정 유효성 검증
2. 학생 ID와 계정 주소 매핑 저장
3. `StudentRegistered(학생해시, 계정주소)`  이벤트 발생

### _validateAccount

```solidity
function _validateAccount() internal view returns (bytes32)

```

- 호출자의 계정 유효성 검증
1. 호출자의 학생 ID 조회
2. 학생 ID 존재 여부 확인
3. 학생 ID와 호출자 계정 주소 일치 여부 확인

### submitDocument

```solidity
function submitDocument(bytes32 docHash) external returns (uint256) whenNotPaused

```

- 학생이 문서 제출
- `docHash`: 문서 해시
1. 계정 유효성 검증
2. 문서 제출 정보 저장
3. `DocSubmitted(제출된 문서 인덱스, 학생해시, 문서해시)` 이벤트 발생

### approveDocument

```solidity
function approveDocument(uint256 documentIndex, uint256 amount, bytes32 reasonHash) external onlyAdmin

```

- 관리자가 문서 승인 또는 거부
- `documentIndex`: 문서 인덱스
- `amount`: 지급할 마일리지 양(0이면 거부)
- `reasonHash`: 처리 이유 해시
1. 문서 인덱스와 상태 검증
2. 금액이 0이면 거부 처리
3. 승인 시 상태 업데이트 및 토큰 발행
4. `DocApproved(승인된 문서 인덱스, 학생해시, 마일리지 토큰량)` 이벤트 발생

### burnFrom

```solidity
function burnFrom(bytes32 studentId, address account, uint256 amount) external onlyAdmin

```

- 학생의 마일리지 토큰 소각(회수)
- `studentId`: 학생 식별자
- `account`: 계정 주소
- `amount`: 소각할 양
1. 계정 또는 학생 ID로 대상 확인 - `account`와 `studentId` 둘 중 0이아닌 값을 기준으로 학생 찾음
2. 토큰 소각 실행
3. `MileageBurned(학생 해시, 하생 계정, 회수한 어드민, 수량)`이벤트 발생

### proposeAccountChange

```solidity
function proposeAccountChange(address targetAccount) external whenNotPaused

```

- 학생이 계정 변경 요청함
- `targetAccount`: 변경하려는 대상 계정 주소
1. 대상 계정 유효성 검증
2. 현재 계정 검증
3. 변경 요청 정보 저장
4. `AccountChangeProposed(학생해시, 현재 계정 주소, 변경할 계정 주소)``이벤트 발생

### confirmAccountChange

```solidity
function confirmAccountChange(bytes32 studentId) external whenNotPaused

```

- 새 계정에서 계정 변경 요청 확인
- `studentId`: 학생 식별자
1. 요청 유효성 검증
2. 학생 기록 업데이트
3. 토큰 잔액 이전
4. `AccountChangeConfirmed(학생해시, 현재 계정 주소, 바꿀주소)`이벤트 발생
5. `AccountChanged(학생해시, 기존 계정 주소,  바뀐 계정 주소)` 이벤트 발생

### changeAccount

```solidity
function changeAccount(bytes32 studentId, address targetAccount) external onlyAdmin

```

- 관리자가 학생 계정 직접 변경
- `studentId`: 학생 식별자
- `targetAccount`: 새 계정 주소
1. 현재 계정 정보 조회
2. 학생 기록 업데이트
3. 토큰 잔액 이전
4. `AccountChanged(학생해시, 기존 계정 주소,  바뀐 계정 주소)` 이벤트 발생

### updateStudentRecord

```solidity
function updateStudentRecord(bytes32 studentId, address targetAccount, bool _clear) external onlyAdmin
```

- 관리자가 학생 기록 즉시 업데이트함
- `studentId`: 학생 식별자
- `targetAccount`: 새 계정 주소
- `_clear`: 이전 계정 매핑 삭제 여부
1. 학생 ID 유효성 검증
2. 이전 계정 매핑 삭제(optional)
3. 학생 기록 업데이트
4. `StudentRecordUpdated(학생해시, 기존 계정 주소, 바뀐 주소);` 이벤트 발생

### transferFromToken

```solidity
function transferFromToken(bytes32 fromStudentId, bytes32 toStudentId, uint256 amount) external onlyAdmin
```

- 학생 간 토큰 직접 이전
- `fromStudentId`: 출금 학생 식별자
- `toStudentId`: 입금 학생 식별자
- `amount`: 이전할 마일리지 토큰 수량
1. 학생 계정 주소 조회
2. 토큰 이전

# SwMileageToken contract

## Struct

### Student

```solidity
struct Student {
    address account;
    uint256 balance;
}

```

- 학생 계정과 마일리지 잔액 정보를 저장
- `account`: 학생 계정 주소
- `balance`: 마일리지 잔액

### Node

```solidity
struct Node {
    address next;
    uint256 value;
}

```

- 정렬된 리스트의 노드 구조체
- `next`: 다음 노드 주소
- `value`: 마일리지 잔액

### DataPair

```solidity
struct DataPair {
    address addr;
    uint256 value;
}

```

- 주소와 값 쌍을 저장하는 구조체
- `addr`: 계정 주소
- `value`: 마일리지 잔액

## Event

### UpdateElement

```solidity
event UpdateElement(address indexed account, uint256 indexed prev, uint256 indexed value);

```

- 리스트 요소가 업데이트될 때 발생
- `account`: 업데이트된 계정
- `prev`: 이전 값
- `value`: 새 값

### RemoveElement

```solidity
event RemoveElement(address indexed account);

```

- 리스트에서 요소가 제거될 때 발생
- `account`: 제거된 계정

### AddAdministrator

```solidity
event AddAdministrator(address indexed account);

```

- 관리자가 추가될 때 발생
- `account`: 추가된 관리자 계정

### RemoveAdministrator

```solidity
event RemoveAdministrator(address indexed account);

```

- 관리자가 제거될 때 발생
- `account`: 제거된 관리자 계정

## modifier

### onlyAdmin

```solidity
modifier onlyAdmin()

```

- 함수 호출자가 관리자인지 확인
1. 호출자가 관리자인지 확인
2. 관리자가 아니면 오류 발생
3. 관리자이면 함수 실행

### whenNotPaused

```solidity
modifier whenNotPaused()

```

- 컨트랙트가 일시 중지 상태가 아닌지 확인
1. 컨트랙트 일시 중지 상태 확인
2. 일시 중지 상태면 오류 발생
3. 아니면 함수 실행

## Function

### constructor

```solidity
constructor(string memory name_, string memory symbol_) KIP7(name_, symbol_)

```

- 토큰 이름과 심볼 설정하여 컨트랙트 초기화
- `name_`: 토큰 이름
- `symbol_`: 토큰 심볼

### initialize

```solidity
function initialize(string memory name_, string memory symbol_, address admin) external initializer

```

- 프록시 패턴에서 컨트랙트 초기화에 사용
- `name_`: 토큰 이름
- `symbol_`: 토큰 심볼
- `admin`: 관리자 주소
1. 토큰 이름, 심볼 설정
2. 관리자 추가

### name

```solidity
function name() public view override returns (string memory)

```

- 토큰 이름 반환
1. 저장된 토큰 이름 반환

### symbol

```solidity
function symbol() public view override returns (string memory)

```

- 토큰 심볼 반환
1. 저장된 토큰 심볼 반환

### decimals

```solidity
function decimals() public pure override returns (uint8)

```

- 토큰 소수점 자릿수 반환
- 0 반환 (토큰 수량에 소숫점이 없음 -> **많이 쓰이는 decimals인 18이 아니라 주의해야함**)

### pause

```solidity
function pause() public onlyAdmin

```

- 컨트랙트 기능 일시 중지

### unpause

```solidity
function unpause() public onlyAdmin

```

- 컨트랙트 기능 일시 중지 해제

### mint

```solidity
function mint(address account, uint256 amount) public onlyAdmin

```

- 특정 계정에 마일리지 토큰 발행
- `account`: 토큰을 받을 계정
- `amount`: 발행할 토큰 양

### burn

```solidity
function burn(uint256) public pure override (IKIP7Burnable, KIP7Burnable)

```

- 토큰 소각 기능 비활성화
1. 항상 오류 발생 (유저가 자기 자신 토큰 소각 불가능)

### burnFrom

```solidity
function burnFrom(address account, uint256 amount) public override (IKIP7Burnable, KIP7Burnable) onlyAdmin

```

- 관리자가 특정 계정의 토큰 소각
- `account`: 토큰을 소각할 계정
- `amount`: 소각할 토큰 양

### transferFrom

```solidity
function transferFrom(address from, address to, uint256 amount) public override (IKIP7, KIP7) onlyAdmin returns (bool)

```

- 관리자가 계정 간 토큰 이전
- `from`: 출금 계정
- `to`: 입금 계정
- `amount`: 이전할 토큰 양

### _beforeTokenTransfer

```solidity
function _beforeTokenTransfer(address, address, uint256) internal view override

```

- 토큰 이전 전 호출되는 내부 함수임
- 인자는 무시
1. msg.sender가 어드민인지 확인 - \_transfer 함수 이용한 모든 동작은 어드민만 가능함

### _afterTokenTransfer

```solidity
function _afterTokenTransfer(address from, address to, uint256) internal virtual override

```

- 토큰 이전 후 정렬된 리스트 업데이트함
- `from`: 출금 주소
- `to`: 입금 주소
- `amount`: 이전 금액
1. 발행/소각/이전 유형 확인
    - 발행일 경우에는 from == address(0)
        - 랭킹 리스트에서 마일리지 추가 업데이트
    - 소각일 경우에는 to == address(0)
        - 토큰 balance가 0 인 경우에는 리스트에서 삭제
        - 그렇지 않으면 마일리지 감소 업데이트
    - transfer인 경우에는 from과 to 둘 다 0이아님
        - 감소한 from balance와 증가한 to balance 리스트에서 업데이트
            - 단, from balance가 0인경우 (from 계정의 모든 balance to에게 이전한 경우)는 from을 리스트에서 삭제후 to 업데이트
2. 해당 계정의 리스트 요소 업데이트

### getRankingRange

```solidity
function getRankingRange(uint256 from, uint256 to) external view returns (Student[] memory)

```

- 특정 범위의 학생 랭킹 정보 조회
- `from`: 시작 순위
- `to`: 종료 순위