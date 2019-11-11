## Trie
efficient information reTrieval data structure

![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/Trie.png)

n // number of key in tree
m // maximum string length 
time complexity: insert & search `O(m)`
space complexity : `O(CHA_MAX*m*n)`



```c++
#include <cstdio>
#include <cstring>
#include <vector>
#include <algorithm>

using namespace std;

const int MAX_CHA = 26;

struct Trie {
	Trie* children[MAX_CHA];    
	bool finish;   

	Trie() {
		fill(children, children+MAX_CHA, nullptr );
        finish = false;
	}
	~Trie() {
		for (int i = 0; i < MAX_CHA; i++)
			if (children[i])
				delete children[i];
	}

	void insert(const char* key) {
		if (key[0] == '\0')
			finish = true;    

		else {
			int next = key[0] - 'A';

			if (children[next] == NULL)
				children[next] = new Trie(); 
			children[next]->insert(key + 1);    
		}
	}
	Trie* find(const char* key) {
		if (*key == '\0')	return this;	

		int next = *key - 'A';
		if (children[next] == NULL)	return NULL;
		return children[next]->find(key + 1); 
	}
};
```



[5052번: 전화번호 목록](https://www.acmicpc.net/problem/5052)


```c++
#include <cstdio>
#include <cstring>
#include <algorithm>

using namespace std;

const int MAX_CHA = 10;

struct Trie {
	Trie* children[MAX_CHA];
	bool finish;

	Trie() {
		fill(children, children + MAX_CHA, nullptr);
		finish = false;
	}
	~Trie() {
		for (int i = 0; i < MAX_CHA; i++)
			if (children[i])
				delete children[i];
	}

	void insert(const char* key) {
		if (*key == '\0')
			finish = true;

		else {
			int next = *key - '0';

			if (children[next] == NULL)
				children[next] = new Trie();
			children[next]->insert(key + 1);
		}
	}
	bool find(const char* key) {
		if (*key == '\0')	return false;
		if (finish) return true;

		int next = *key - '0';
		if (children[next] == NULL)	return NULL;
		return children[next]->find(key + 1);
	}
};


int main() {
	int t;
	scanf("%d", &t);

	while(t--){
		char te[10002][11];
		int n;
		bool rel = true;

		scanf("%d", &n);

		Trie* root = new Trie;

		for (int i = 0; i < n; i++) {
			scanf("%s",& te[i]);
			root->insert(te[i]);
		}
		for (int i = 0; i < n; i++) {
			if (root->find(te[i])) rel = false;
		}
		printf("%s\n", rel ? "YES" : "NO");

		delete root;
	}
}

```


### 참고자료
* [geeksforgeeks](https://www.geeksforgeeks.org/trie-insert-and-search/)
* [Ries 마법의 슈퍼마리오](https://m.blog.naver.com/PostView.nhn?blogId=kks227&logNo=220938122295&proxyReferer=https%3A%2F%2Fwww.google.com%2F)
* [JASON 자손9319](https://jason9319.tistory.com/129)
