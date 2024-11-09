| contract | |
| -- | -- 
| src/SwMileageToken.sol:SwMileageToken | KIP-7를 상속받은 마일리지 토큰 컨트랙트 |
| src/SortedList.sol | 정렬된 리스트를 유지하는 자료구조 |
| src/SwMileageFactory.sol | 토큰 컨트랙트 배포를 쉽게하기 위한 Factory 컨트랙트 (아직은 사용하지 않습니다)|

# SwMileageToken
```solidity
contract SwMileageToken is Context, IKIP7, KIP7, KIP7Burnable, Pausable, Ownable, SortedList
```
## struct
```solidity
struct Student {
	address wallet;
	uint256 balance;
}
```

- `wallet` 학생의 지갑주소
- `balance`  학생이 소유한 마일리지 토큰 갯수

## function
```solidity
constructor(string name_, string symbol_)
```
- `name_` 토큰 이름
- `symbol_` 토큰 심볼

토큰의 이름과 심볼을 설정 합니다. 컨트랙트 배포시 최초 1회만 호출됩니다. `Ownable`을 상속받고 있기 때문에, 이 컨트랙트를 배포한 계정(`msg.sender`)이 **owner**로 지정됩니다. 

```solidity
function mint(address _account, uint256 _amount) public onlyOwner whenNotPaused
```
- `_account` 토큰을 지급할 계정
- `_amount` 지급할 토큰의 양

토큰을 `_amount`만큼 발행해서 `_account` 주소에 지급합니다. 	`onlyOwner` 제한자 때문에 **owner**로 지정된 계정만 이 함수를 사용할 수 있습니다. (= owner만 토큰 발행 가능)

```solidity
function burnFrom(address account, uint256 amount) public override onlyOwner whenNotPaused
```
- `account` 토큰을 소각할 주소
- `amount` 소각할 토큰의 양

이 함수를 실행한 주소(`msg.sender`)가 `account` 주소가 가지고 있는 토큰을 `amount`만큼 소각합니다. `onlyOwner` 제한자 때문에 owner만 이 함수를 사용할 수 있습니다. allowance를 체크하지 않기 때문에 **owner 주소는 특정 학생 지갑 주소의 토큰을 원하는 대로 소각할 수 있습니다.** 


```solidity
function rankingRange(uint256 from, uint256 to) external view returns (Student[] memory)
```

- input
	- `from` 리스트를 가져오기 시작할 rank
	- `to` 끝 rank
- return
	- 정렬된 `Student`구조체 배열

랭킹을 가져오는 함수. `from`은 가져오기 시작할 등수, `to`는 마지막으로 가져올 등수 입니다. `from`은 1이상의 정수, `to`는 1이상의 정수이고 `from`보다 크거나 같아야합니다.

- example
	```solidity
	rankingRange(1, 25); // 마일리지 기준으로 1등 부터 25등 까지의 학생 정보를 가져옴
	rankingRange(26, 50); // 마일리지 기준으로 26등 부터 50등 까지의 학생 정보를 가져옴
	```


---

### internal function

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

