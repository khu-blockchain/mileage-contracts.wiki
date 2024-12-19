| contract | |
| -- | -- 
| src/SwMileageToken.sol:SwMileageToken | KIP-7를 상속받은 마일리지 토큰 컨트랙트 |
| src/SortedList.sol:SortedList | 정렬된 리스트를 유지하는 자료구조 |
| src/SwMileageFactory.sol:SwMileageTokenFactory | 토큰 컨트랙트 배포를 쉽게하기 위한 Factory 컨트랙트 |
- version: 1.0.1
# SwMileageTokenFactory
```solidity
contract SwMileageTokenFactory
```
마일리지 토큰을 배포하는 factory 컨트랙트

## event
```solidity
event MileageTokenCreated(address indexed tokenAddress)
```
마일리지 토큰이 성공적으로 온체인에 배포되면 발생하는 event
- `tokenAddress` 새로 생성된 토큰 컨트랙트의 주소

## function
```solidity
function deploy(string memory name, string memory symbol) external returns (address)
```
새로운 마일리지 토큰 컨트랙트를 배포
- `name` 생성할 토큰의 이름
- `symbol` 생성할 토큰의 심볼
`name`과 `symbol`은 `SwMileageToken` 생성시 `constructor(string name_, string symbol_)`에 사용
- 반환값
  - 새로 배포한 컨트랙트의 주소

# SwMileageToken
```solidity
contract SwMileageToken is Context, IKIP7, KIP7, KIP7Burnable, Pausable, Admin, SortedList
```

## struct
### Student
학생의 지갑주소와 마일리지 점수 구조체
```solidity
struct Student {
    address account;
    uint256 balance;
}
```
- `account` 학생의 지갑주소
- `balance` 학생이 소유한 마일리지 토큰 갯수


## event
트랜잭션이 실행된 뒤 발생할 수 있는 이벤트
```solidity
// SortedList.sol
event UpdateElement(address indexed addr, uint256 indexed prev, uint256 indexed value);
event RemoveElement(address indexed addr);
```
```solidity
// SwMileageFactory.sol
event MileageTokenCreated(address indexed tokenAddress);
```
```solidity
// Admin.sol
event AddAdministrator(address indexed account);
event RemoveAdministrator(address indexed account);
```
```solidity
// IKIP7.sol
event Transfer(address indexed from, address indexed to, uint256 value);
event Approval(address indexed owner, address indexed spender, uint256 value);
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
### constructor
```solidity
constructor(string name_, string symbol_)
```
토큰의 이름과 심볼을 설정 합니다. 컨트랙트 배포시 최초 1회만 호출됩니다. KIP7 생성자를 호출합니다. Admin 생성자를 호출하여 컨트랙트를 배포한 `msg.sender`가 최초 어드민으로 추가됩니다.

- `name_` 토큰 이름
- `symbol_` 토큰 심볼


### isAdmin
```solidity
function isAdmin(address account) public view returns (bool) 
```
`account` 주소가 admin인지 확인합니다. admin이 맞으면 `true` 아니면 `false`를 반환합니다.
### addAdmin, removeAdmin
```solidity
function addAdmin(
	address account
) public virtual onlyAdmin

function removeAdmin(
	address account
) public virtual onlyAdmin
```

- `addAdmin`
	- `account`주소를 어드민 집합에 등록합니다.
- `removeAdmin`
	- `account` 주소를 어드민 집합에서 삭제합니다.

### blocked KIP-7 functions
```solidity
function burn(
    uint256 /* amount */
) public pure override {
    require(false, "Blocked");
}
////

function _approve(address, /* owner */ address, /* spender */ uint256 /* amount */ ) internal pure override {
    require(false, "Blocked");
}

function _transfer(address, /* from */ address, /* to */ uint256 /* amount */ ) internal pure override {
    require(false, "Blocked");
}
```
`_approve`와 `_transfer`을 실행하지 못하도록 합니다. 이 두 함수를 거치지 않고 balance 상태를 변경할 수 있는 방법은 `mint`, `burn`, `burnFrom`이 존재하는데, `mint`와 `burnFrom`은 admin만 실행가능합니다. `burn` 또한 빈 함수로 오버라이딩 하여 정상적으로 동작할 수 없게 합니다.

### mint
```solidity
function mint(address account, uint256 amount) public onlyAdmin whenNotPaused
```
토큰을 `amount`만큼 발행해서 `account` 주소에 지급합니다.  `onlyAdmin` 제한자 때문에 **Admin**로 지정된 계정만 이 함수를 사용할 수 있습니다. (= admin만 토큰 발행 가능)

- `account` 토큰을 지급할 계정
- `amount` 지급할 토큰의 양

이후에 언급될 `_beforeTokenTransfer` 함수를 이용하여 `mint`일 경우 랭킹 리스트에 `account`와 증가한`balance`를 업데이트 합니다. 내부적으로 `mint`전에 balance가 0이었던 학생은 리스트에 새롭게 추가됩니다. 다른 경우에는 기존 balance를 업데이트합니다.

컨트랙트 내부에서 `mint` 호출 전, 후 모두 랭킹 리스트는 내림차순으로 정렬되어 있습니다. (불변)

### burnFrom
```solidity
function burnFrom(address account, uint256 amount) public override onlyAdmin whenNotPaused
```
이 함수를 실행한 주소(`msg.sender`)가 `account` 주소가 가지고 있는 토큰을 `amount`만큼 소각합니다. `onlyAdmin` 제한자 때문에 Admin만 이 함수를 사용할 수 있습니다. allowance를 체크하지 않기 때문에 Admin 주소는 특정 학생 지갑 주소의 토큰을 원하는 만큼 소각할 수 있습니다. 

- `account` 토큰을 소각할 주소
- `amount` 소각할 토큰의 양

이후에 언급될 `_beforeTokenTransfer` 함수를 이용하여 `burn`(`burnFrom` 내부적으로 `burn`호출) 일 경우 감소된 balance를 보유 마일리지 토큰 갯수 내림차순으로 정렬되어 관리되는 리스트에 `account`와 `balance`를 업데이트 합니다. 내부적으로 `burn`과정을 수행한 이후에 balance가 0이되면 리스트에서 삭제됩니다. 다른 경우에는 기존 balance를 업데이트합니다.

컨트랙트 내부에서 `burn` 호출 전, 후 모두 랭킹 리스트는 내림차순으로 정렬되어 있습니다. (불변)

### getRankingRange
```solidity
function getRankingRange(uint256 from, uint256 to) external view returns (Student[] memory)
```

랭킹 리스트를 가져오는 함수. `from`은 가져오기 시작할 등수, `to`는 마지막으로 가져올 등수 입니다. 랭킹 \[from, to\](닫힌 구간) 사이의 학생 정보 목록을 가져옵니다. `to`는 1이상의 정수이고 `from`보다 크거나 같아야합니다.

- `from` 리스트를 가져오기 시작할 rank. 1이상의 정수
- `to` 리스트에 포함할 마지막 rank. `from <= to`
- return 값
    - 정렬된 `Student`구조체 배열 (tuple: `(address,uint256)[]`)
- 예시
```solidity
getRankingRange(1, 25); // 마일리지 기준으로 1등 부터 25등 까지의 학생 정보를 가져옴
getRankingRange(26, 50); // 마일리지 기준으로 26등 부터 50등 까지의 학생 정보를 가져옴
```


## internal function

### 

```solidity
function _beforeTokenTransfer(address from, address to, uint256 amount) internal pure override {
	require(from == address(0) || to == address(0), "only mint or burn");
}
```

KIP-7 내부에서 토큰이 이동하는 경우 토큰이 이동하기 전에 호출되는 hook 함수 입니다. 학생 주소 간의 `approve`를 막기위해서 `from`과 `to` 둘 중 적어도 하나는 `0`인 경우 (mint 혹은 burn하는 경우)에만 require문을 통과합니다.

```solidity
function _afterTokenTransfer(address from, address to, uint256 amount) internal override
```

토큰 이동시에 balance를 기준으로 내림차순 정렬된 리스트를 업데이트 합니다.