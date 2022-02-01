### 포인터 기본 

### 포인터 배열 

### 포인터 2차원 배열  
<pre><code>#include <string.h>   // memset 함수 사용을 위해 include
 
/* 메모리 할당 */ 
int **arr = new int*[sizeY];
for(int i = 0; i < sizeY; ++i) {
    arr[i] = new int[sizeX];
    memset(arr[i], 0, sizeof(int)*sizeX);   // 메모리 공간을 0으로 초기화
}
 
/* 메모리 해제 */
for(int i = 0; i < sizeY; ++i) {
    delete [] arr[i];
}
delete [] arr;
</code></pre>
[출처](https://danny-factory.tistory.com/152)

### 문자열 포인터 

### new 키워드 
<pre><code>//new 키워드사용법
int *p = new int[size];
</code></pre>

### malloc
<pre><code>//malloc 사용법
int *p = (int*)malloc(sizeof(int) * 10) // 4바이트 메모리 10개 할당 
</code></pre>

### calloc

### memset 
- memset(초기화할 포인터 주소, 초깃값, sizeof(초기화할 배열));  
- memset(arr, 0, sizeof(arr));  // 벡터
- memset(isVisited, false, sizeof(isVisited)); // 배열  
<pre><code>//memset사용법
memset(arr, 0, sizeof(int)*(N+2)); // 동적할당으로 배열을 만든경우 사이즈를 알수 없으므로 이렇게 만든다
free(arr);
</code></pre>

### delete 
<pre><code>//배열 제거
delete[] arr;
</code></pre>

### 참고
[referece](https://blog.naver.com/c9437236/222454321760)