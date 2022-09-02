## What is Moya
Moya의 아이디어는 아래의 그림으로 해결된다.
<img width="644" alt="스크린샷 2022-09-02 오후 5 44 53" src="https://user-images.githubusercontent.com/69891604/188101116-1b229688-080e-4396-8a60-4f718a7334c3.png">


Moya는 URLSession을 추상화한 AlamoFire을 다시 추상화한 프레임워크로 Network Layer를 탬플릿화해서 재사용성을 높히고, 개발자가 request, response에 신경쓰도록 한다.

## MOMO의 네트워크 레이어
사실 Moya를 사용했어도 되었지만, Moya를 사용하지 않고, Moya 처럼 구현해보자는 취지, 또한 Moya의 모든 기능을 쓰지 않을 것인데 굳이 서드파티가 필요할까 라는 생각으로 Moya와 비슷한 MOMO 네트워크 레이어를 구축했다. 

## `APIable`
```swift
protocol APIable {
  var contentType: ContentType { get }
  var requestType: RequestType { get }
  var encodingType: EncodingType {get}
  var header: [String: String]? { get }
  var url: String { get }
  var param: [String: String?]? { get }
}
```
`APIable` 프로토콜을 채택하면, request에 필요한 정보를 작성해야한다. EncodingType에는 Momo에서 쓰이는 방식은 URLEncoding과 JSONEncoding이 존재한다. RequestType은 CRUD가 REST형태로 되어있다. ContentType에도 각각 contentType에 대한 header가 만들어져 있다.
```swift
enum EncodingType {
  case URLEncoding
  case JSONEncoding
}

enum RequestType: String {
  case get = "GET"
  case post = "POST"
  case delete = "DELETE"
  case patch = "PATCH"
  case put = "PUT"
  
  var method: String {
    return self.rawValue
  }
}

enum ContentType {
  case multiPartForm
  case jsonData
  case HTMLform
  case noBody
  
  var description: String {
    switch self {
    case .multiPartForm:
      return "multipart/form-data"
    case .jsonData:
      return "aplication/json"
    case .HTMLform:
      return "application/x-www-form-urlencoded"
    case .noBody:
      return ""
    }
  }
```
### GetApi
GetApi은 `APIable` 채택한 `enum`이다. 각 `case`는 모두 해당 `APIable`에 선언되어있는 변수들이 구현되어야 한다. 또한 request에 필요한 `param`은 모두 `enum`의 `associate value`로 받는다. 
```swift
enum GetApi: APIable {
  
  case loginGet(token: String)
  case userGet(token: String)
  case policyGet(token: String, keyword: String?, location: String?, category: Filter?, page: Int)

}
```
case에 맞게 APIable에 선언된 변수의 구현이 필요하다.


**ContentType**
```swift
var contentType: ContentType {
    switch self {
    case .loginGet, .userGet, .policyGet:
      return .jsonData
    default:
      return .noBody
    }
  }
```


**EncodingType**
```swift
var encodingType: EncodingType {
    switch self {
    case .loginGet, .userGet:
      return .JSONEncoding
    case .policyGet:
      return .URLEncoding
    default:
      return .JSONEncoding
    }
  }
```


**requestType**
```swift
 var requestType: RequestType {
    return .get
  }
```


**URL**
```swift
var url: String {
    switch self {
    case .policyGet:
      return makePathtoURL(path: "/policy")
    case .loginGet:
      return makePathtoURL(path: "/auth/login")
    case .userGet:
      return makePathtoURL(path: "/member")
  }
}
```


**param**
```swift
var param: [String : String?]? {
    switch self {
    case .loginGet(_), .userGet(_):
      return nil
    case .policyGet(_, let keyword, let location, let category, let page):
      return ["keyword": keyword, "location": location, "category": category?.rawValue, "page": String(page)]
    default:
      return nil
    }
  }
```


**header**
```swift
var header: [String : String]? {
    switch self {
    case .policyGet(let token, _, _, _, _), .loginGet(let token), .userGet(let token):
      return [ "Authorization" : "Bearer \(token)"]
    default:
      return nil
    }
  }
```

