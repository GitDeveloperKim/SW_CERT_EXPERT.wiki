
### ios_base::sync_with_stdio(false); cout.tie(NULL); cin.tie(NULL); 사용하는 이유    
[참고](https://jaimemin.tistory.com/1521)

### pair 사용법  
<pre><code>pair<>
</code></pre>

### sort 방법
[링크](https://blog.naver.com/sr4/222402045140)  
  
<pre><code>// 선언
vector< pair< int, int > > line; 

for (int i = 0; i < N; i++) {
    int from, to;
    scanf("%d %d", &from, &to);
    line.push_back(make_pair(from, to)); // 입력 make_pair(type, type)
}

// 부분 sort
sort(line.begin(), line.end());

// 출력
for (auto p : line) {
    cout << p.first << " " << p.second << endl;
} </code></pre>
  
- make_pair 없애고 emplace_back 으로 집어넣기 
<pre><code>// 선언
vector<pair<int, int>> line; 
int dp[102] = { 0, };
int answer = 0;

scanf("%d", &N);

line.emplace_back(0, 0);
for (int i = 0; i < N; i++) {
    int from = 0, to = 0;
    scanf("%d %d", &from, &to);
    line.emplace_back(from, to);
}
</code></pre>
### 우선순위 큐(힙)
<pre><code>priority_queue<pair<int, int>> pq;
</code></pre>


### #include < algorithm > 정리
[참고](https://9327144.tistory.com/entry/%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98%EC%9D%84-%EC%9C%84%ED%95%9C-C-STL-Alogrithm)  

### memset 사용법  
- memset(초기화할 포인터 주소, 초깃값, sizeof(초기화할 배열));  
- memset(arr, 0, sizeof(arr));  
- memset(isVisited, false, sizeof(isVisited));  