### Mongoose

- [참고](https://poiemaweb.com/mongoose)
- Node.js와 MongoDB를 위한 ODM (Object Document Mapping)
    
    자바스크립트 object와 mongoDB의 데이터를 매핑하여 간편한 CRUD를 가능하게 한다.
    
- 필요에 따라 확장 및 변경이 가능한 자체 검증(Validation)과 타입 변환(Casting)이 가능하며 Express와 사용하면 MVC concept 구현이 용이하다.
- **스키마**
    
    mongoDB에 저장되는 document의 Data 구조, 즉 필드 타입에 관한 정보를 JSON 형태로 정의한 것으로 RDBMS의 테이블 정의와 유사한 개념이다.
    
    mongoDB의 Schema-less한 특성 때문에 자유롭게 데이터를 넣을 수 있지만 때로는 이 자유로움이 불편함을 초래한다. 명시적인 구조가 없기에 어떤 필드가 어떤 데이터 타입인지 알기 어려운 단점이 있다. mongoose는 이러한 문제를 보완하기 위해 Schema를 사용한다. 
    
    mongoDB에 데이터를 넣기 전에 노드 서버단에서 데이터를 한번 필터링해주는 역할을 한다.
    
    - Validation (자체 검증)
        
        Schema에 데이터 type을 구체적으로 작성할 수록 자동으로 validation 되기 때문에 편해진다. 예를 들어 Number로 설정된 필드에 String을 넣으면 document 데이터에 포함되지 않는다.
        
- **Model**
    
    model() 메소드에 문자열과 Schema를 전달하여 model을 생성한다. 
    
    model은 생성자 이므로 instance를 생성할 수 있는데 이는 개별 document를 나타낸다. instance 생성시 생성자에 초기값을 전달하거나 instance 생성 후 속성과 값을 추가하여 document를 생성한다.
    
- Queries
    - [참고](https://mongoosejs.com/docs/queries.html)
    - mongoose query는 두 가지 방법 중 하나로 실행할 수 있다.
        - **callback function을 활용하는 방법**
        - **query에는** `.then()` **함수가 있으므로 promise로 사용할 수도 있다.** <br>

    - callback 사용 예시 ([참고](https://github.com/ssbinn/songle/commit/840fae9a20768e51cc175d984f88a469d79c2d1a))
    
    ```javascript
    // controllers/videoController.js
    
    export const home = (req, res) => {
        Video.find({}, (error, videos) => {
            console.log("errors", error);
            console.log("docs", videos);
        });
    
        console.log("hello")
        return res.render("home", { pageTitle: "Home" }); 
    /*
    hello
    GET / 304 198.746 ms - -
    errors null
    docs []
    */
    ```
    
    `.find()` 는 DB 검색에 사용되는 함수이다. database는 javascript 외부의 것이고, 오류가 발생하거나 언제 실행이 완료될 지 모르기 때문에 비동기적으로 동작하는 callback function을 사용하는 것이다. 
    
    `/` 페이지를 request → hello 출력 → template(`/` 페이지) render → request가 완성되어 logger 출력 → error, videos 출력
 <br><br>


    - callback 사용 예시 2
    
    DB 검색이 끝나지 않았는데 rendering 되는 것을 방지하기 위해 코드 수정함 
    
    ```javascript
    export const home = (req, res) => {
        Video.find({}, (error, videos) => {
    				console.log("search finished");  // 가장 마지막에 실행되는 부분
            return res.render("home", { pageTitle: "Home", videos: [] });  // 가장 마지막에 실행되는 부분
        }); 
    		console.log("I finish first"); 
    }
    /*
    I finish first
    search finished
    GET / 304 208.157 ms - -
    */
    ``` 

    - promise 사용 예시 <br>
    
    ```javascript
    export const home = async (req, res) => {
    		const videos = await Video.find({});
    		console.log("finish");
    		console.log(videos);
    		return res.render("home", { pageTitle: "Home", videos: [] });
    }
    /*
    finish
    []
    GET / 304 191.115 ms - -
    */
    ```
    
    **(async-await와 callback과의 차이점)** 
    
    await를 find 앞에 적어서 javascript가 database에게 결과 값을 받을 때까지 계속 기다리게 하고, find는 검색한 결과를 바로 출력해 보인다. 
    
    🤙 참고) 공식문서에 따르면 mongoose queries는 promise가 아니라고 나와있다. 편의상 `async/await` 에 대한 `.then()` 함수가 있다고 한다. 또한 promise와 달리 쿼리의 .then()을 호출하면 쿼리를 여러 번 실행할 수 있다고 함 (더 써보면서 이해해보자) <br>

<br>

- Middleware (pre and post hooks 라고도 불림)
    - [참고](https://mongoosejs.com/docs/middleware.html)
    
    express에서의 미들웨어는 request를 중간에 가로채서 뭔가를 하고 request를 이어서 처리했다. mongoose에서도 비슷하게 **document에 무슨 일이 생기기 전이나 후에 미들웨어를 적용할 수 있다.** <br><br>
    
    동영상 업로드 또는 수정 시 해시태그를 처리하는 미들웨어를 만들어보려 한다.
    
    먼저 직접 영상을 업로드해서 생성하기 전에 해시태그를 처리하려 하는데, 이 때 중요한 점은 미들웨어를 model이 생성되기 전에 만들어야 한다. (코드 순서 유의) 
    
    > `this` 는 저장하고자 하는 document를 가리킨다. <br>
    
    - pre middleware를 save 이벤트에 적용시킴
    
    미들웨어 코드의 실행 흐름의 이해를 돕기 위해 콘솔에 print 해보았다.
    
    ```javascript
    // controllers/videoController.js
    
    export const postUpload = async (req, res) => {
        const { title, description, hashtags } = req.body;
        console.log("첫 번째");
    
        try {
            await Video.create({
                title,
                description,
                hashtags,
            });
            console.log("마지막");
            return res.redirect("/");  // 동영상 업로드 완료 시 -> 메인 페이지로 이동
        }
        catch (error) {
            return res.render("upload", { pageTitle: "Upload", errMessage: error._message });
        }
    }
    ```
    
    ```javascript
    // models/Video.js
    
    videoSchema.pre('save', async function () {
        console.log("두 번째");  
        this.hashtags = this.hashtags[0]
            .split(",")
            .map((tag) => (tag.startsWith("#") ? tag : `#${tag}`));  // ['t,a,g'] -> ['#t', '#a', '#g']
    });  // model 생성 전에 미들웨어 생성
    
    const Video = mongoose.model("video", videoSchema);
    
    /*
    첫 번째
    두 번째
    마지막
    */
    ```
    
    동영상 수정 시 해시태그를 처리하는 미들웨어를 만드려고 보니 pre 및 post save() hooks 는 update(), findOneAndUpdate() 등에서 실행되지 않는다고 한다. 
    
    > 참고) PostEdit 컨트롤러에서 사용 중인 findByIdAndUpdate는 findOneAndUpdate 쿼리를 생성(호출) 한다.
    
    그리고 findOneAndUpdate 에서는 업데이트하려는 document에 접근할 수 없다. 
    
    그렇다면 어차피 해시태그를 처리하는 미들웨어가 동영상 업로드, 수정 컨트롤러 두 군데에 필요하기 때문에 pre(’save’) middleware 를 삭제하고 **사용자 정의 메소드**를 추가하자. <br><br>
    
    - **Statics** (사용자 정의 메소드)
    
    Schema의 statics 프로퍼티에 사용자 정의 메소드를 추가할 수 있다.


<br>
    
- mongoose의 좋은 쿼리 엔진
    
    문서들을 보여주는 방식을 정할수 있고, 어떻게 검색할지도 수정할 수 있고 어떻게 정렬할지도 정할 수 있다 (더 써보면서 이해해보자)