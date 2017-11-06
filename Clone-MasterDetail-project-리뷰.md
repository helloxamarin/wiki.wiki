## Models
별거 없음

## Services

- [IDataStore.cs](https://github.com/helloxamarin/CloneMasterDetail/blob/master/CloneMasterDetail/CloneMasterDetail/Services/IDataStore.cs)
  - interface는 앞에 "I"를 붙인다.
  - Store 서비스는 모두 async로 정의한다.
  - Geneeric

- [MockDataStore.cs](https://github.com/helloxamarin/CloneMasterDetail/blob/master/CloneMasterDetail/CloneMasterDetail/Services/MockDataStore.cs)
  - Guid 클래스
  - Task.FromResult 메서드

## ViewModels
- [BaseViewModel.cs](https://github.com/helloxamarin/CloneMasterDetail/blob/master/CloneMasterDetail/CloneMasterDetail/ViewModels/BaseViewModel.cs)
  - DependencyService
  - `??` 문법
  - `ref` keyword
  - `#region`~`#endregion` 매크로
  - `SetProperty` 메서드 구현