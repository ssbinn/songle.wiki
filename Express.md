### Express

- [참고](https://expressjs.com/en/4x/api.html)
- app.listen

```javascript
import express from "express";

const PORT = 4000;
const app = express();  //express 애플리케이션 생성

const handleListening = () => console.log(`http://localhost:${PORT}`);

app.listen(PORT, handleListening); 
```

애플리케이션 생성 후 지정한 호스트 및 포트에 연결을 바인딩하고 수신 대기. 주소로 이동하면 `cannot GET /` 에러를 볼 수 있다. 이동 후 아무것도 하지 않았지만 자동으로 `/` 페이지를 get 하려 한다. 사용자가 원하는 걸 요청할 때, 예를 들어 어떤 페이지에 접속하려 할 때 사용자가 직접 get request하는 것이 아닌 **브라우저가 get request를 보내는 것**

- controller, middleware
    - controller는 req, res, next argument를 가짐
    - **middleware는 request와 respond 사이를 거쳐가는 함수들을 말함**
    - `next()` 함수를 통해서 다음 함수로로 현재 요청을 넘길 수 있고, `next` 를 통해 **순차적으로 처리**된다.
    - 모든 middleware는 controller가 될 수 있고, 모든 controller는 middleware가 될 수 있다. next 함수를 호출해야지만 middleware임을 알 수 있다. finalware의 경우 마지막 함수이기 때문에 next argument를 가질 필요가 없다.
    - `application.use()` : global middleware를 만들 수 있게 한다. (어느 URL에도 작동하는 middleware)

- 라우터 (Router)
    - 라우터는 공통 시작 부분을 기반으로 URL을 그룹화하는 방법이다.
    - 클라이언트의 요청 경로(path)를 보고 이 요청을 처리할 수 있는 곳으로 기능을 전달해주는 역할을 하는데, 이러한 역할을 **라우팅**이라고 한다.
    - express에서는 라우터를 미들웨어로서 제공함
    - 미들웨어를 Routes를 사용하기 전에 사용해야 한다 → 라우터를 사용하는 코드가 아래에 있어야 한다는 얘기야
        
        ```jsx
        // ex.
        app.use(express.urlencoded({ extended: true })); 
        app.use("/", globalRouter);
        ```
        

- Default Export, 그냥 Export

- URL Parameters  `:`
    - express가 변수로 인식함
    - URL 파라미터를 통해 라우터 코드에 미리 정의해놓으면 controller에서 `req.params` 로 접근 가능하다.
    - 주의할 점
    
    ```jsx
    // src/routers/videoRouter.js
    
    const videoRouter = express.Router();
    
    videoRouter.get("/:id", watch);     // 1
    videoRouter.get("/upload", upload); // 2
    ```
    
    ```jsx
    // src/controllers/videoController.js
    
    export const watch = (req, res) => res.send("Watch");
    export const upload = (req, res) => res.send("Upload");
    ```
    
    1번처럼 URL 파라미터를 사용하는 코드가 제일 상단에 있을 경우, express는 upload도 id로 인식한다. 1번 코드를 먼저 읽고 id(변수)자리에 upload가 있으니 id로 인식하는 것이다. /upload 경로에 접속하면 기대하는 Upload 메시지가 아닌 Watch 메시지가 있을 것이다. **request는 맨 위의 코드를 먼저 보기 때문에** 2번 코드를 제일 상단에 두어야 원하는 결과로 Upload 메시지를 볼 수 있다.
    
- 정규식
    - [참고](https://www.regexpal.com/)
        
        `(\d+)`에서 **자바스크립트니까 `\` 를 하나 더 추가하여 아래처럼 사용할 수 있다. (정규식 수정할 때 알아보자)**
        
        ```jsx
        // Router
        videoRouter.get("/:id(\\d+)", watch);
        
        // Controller
        export const watch = (req, res) => {
            console.log(req.params);  // ..생략
        }
        ```
        
        여기서 `:id` 를 생략한다면 controller의 req.params에 아무것도 담기지 않으니 주의
        

### Pug

- [참고](https://www.npmjs.com/package/pug)
- express에서 지원하는 자바스크립트로 구현된 템플릿 엔진
- pug 문법으로 코드 작성 시 pug는 자바스크립트를 실행한 후 렌더링하여 평범한 HTML로 변환하고, HTML 코드의 반복을 크게 줄일 수 있다.
- **템플릿 엔진이란?**
    - 외부 소스로부터 데이터나 소스 코드를 받아서 컴파일링하고, 그것을 HTML 문서로 렌더링한다.
    - 정적 페이지를 **재사용**할 수 있게 해주고, 데이터베이스나 소스 코드로 부터 데이터를 받아서 컴파일링함으로써 동적 페이지를 만들 수 있게 해준다.
- 설치 후 `app.set("view engine", "pug");` 으로 **view 엔진**을 pug로 세팅하면, express는 HTML을 리턴하기 위해 pug를 사용할 것이다.
- `#{ }` : 변수와 텍스트를 섞어서 작성하는 방식
    - 태그의 속성(attribute)에는 사용할 수 없으므로 백틱 사용
- Partials - HTML 한 조각
- extends, block
- Mixins
    - **데이터를 받을 수 있는**, 미리 만들어진 HTML block
    - **여러 페이지에 컴포넌트를 재사용해야 할 때 사용**
        
        ex) 유튜브의 경우 어떤 사람의 채널을 들어가던 간에 똑같이 썸네일, 제목, 조회수가 보이는 비디오 component를 여러 페이지에서 재사용한다.