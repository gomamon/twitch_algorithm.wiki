#include <stdio.h>
#include <queue>
#include <algorithm>
#include <vector>
using namespace std;

int t[102][102][102];
int dx[] = {0,0,1,-1,0,0};
int dy[] = {0,0,0,0,1,-1};
int dz[] = {1,-1,0,0,0,0};
int m,n,h;
int ans=0;

void bfs(){

	queue < pair< int, pair<int, int> > > q;
	
	for(int i=0 ; i<h ; i++){
		for(int j=0 ; j<n ; j++){
			for(int k=0 ; k<m ; k++){
				if(t[k][j][i]==1)
					q.push( make_pair ( k , make_pair(j,i) ) );
			}
		}
	}

	while(!q.empty()){
		int nowx = q.front().first;
		int nowy = q.front().second.first;
		int nowz = q.front().second.second;

		
		for( int i=0 ; i < 6 ; i++ ){
			if(nowx+dx[i] < m && nowx+dx[i] >= 0 && 
				nowy+dy[i] < n && nowy+dy[i] >= 0 &&
				nowz+dz[i] < h && nowz+dz[i] >= 0 &&
				t[nowx+dx[i]][nowy + dy[i]][nowz+dz[i]]==0  
				)
			{
				t[nowx + dx[i]][nowy+dy[i]][nowz+dz[i]] = t[nowx][nowy][nowz]+1;
				q.push( make_pair ( nowx + dx[i], make_pair( nowy+dy[i],nowz+dz[i] ) ) );
			}
		}
		
		q.pop();
		

	}

}


int main(){


	scanf("%d%d%d",&m,&n,&h);

	for(int i=0 ; i<h ; i++){
		for(int j=0 ; j<n ; j++){
			for(int k=0 ; k<m ; k++){
				scanf("%d",&t[k][j][i]);
			}
		}
	}
	
	bfs();
	
	for(int i=0 ; i<h ; i++){
		for(int j=0 ; j<n ; j++){
			for(int k=0 ; k<m ; k++){
				if(t[k][j][i]==0){
					 printf("-1\n");
					 return 0;
				}
			ans = max(ans,t[k][j][i]);
			}
		}
	}
	printf("%d\n",ans-1);

}