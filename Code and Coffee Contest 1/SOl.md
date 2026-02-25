## Code and Coffee Contest 1
```cpp
#include<iostream>
using namespace std;
//https://codeforces.com/group/wZYF9dvUFt/contest/674660/problem/A
void p1(){
    int a,b,c,d;
    cin>>a>>b>>c>>d;
    if(a==b&&b==c&&c==d){
        cout<<"YES"<<endl;
    }else{
        cout<<"NO"<<endl;
    }
}

//https://codeforces.com/group/wZYF9dvUFt/contest/674660/problem/B
void p2(){
    int x,n;
    cin>>x>>n;
    if(n%2==0){
        cout<<0<<endl;
    }else{
        cout<<x<<endl;
    }    
}

//https://codeforces.com/group/wZYF9dvUFt/contest/674660/problem/C
void p3(){
    int n;
    cin>>n;
    cout<<n-1<<endl;
}

//https://codeforces.com/group/wZYF9dvUFt/contest/674660/problem/D
void p4(){
    int a,b,c;
    cin>>a>>b>>c;
    if(a<b && b<c){
        cout<<"STAIR"<<endl;
    }else if(a<b && b>c){
        cout<<"PEAK"<<endl;
    }else{
        cout<<"NONE"<<endl;
    }
}

//https://codeforces.com/group/wZYF9dvUFt/contest/674660/problem/E
void p5(){
    int a,b,c;
    cin>>a>>b>>c;
    if(a==b){
        cout<<c<<endl;
    }else if(a==c){
        cout<<b<<endl;
    }else{
        cout<<a<<endl;
    }
}

//https://codeforces.com/group/wZYF9dvUFt/contest/674660/problem/F
void p6(){
    string s1,s2,s3;
    cin>>s1>>s2>>s3;
    cout<<s1[0]<<s2[0]<<s3[0]<<endl;
}


//https://codeforces.com/group/wZYF9dvUFt/contest/674660/problem/G
void p7(){
    int rating;
    cin>>rating;
    if(rating>=1900){
        cout<<"Division 1"<<endl;
    }else if(rating>=1600){
        cout<<"Division 2"<<endl;
    }else if(rating>=1400){
        cout<<"Division 3"<<endl;
    }else{
        cout<<"Division 4"<<endl;
    }
}

//https://codeforces.com/group/wZYF9dvUFt/contest/674660/problem/H
void p8(){
    int a,b,c,d;
    cin>>a>>b>>c>>d;
    int cnt=0;
    if(b>a) cnt++;
    if(c>a) cnt++;
    if(d>a) cnt++;
    cout<<cnt<<endl;
}

//https://codeforces.com/group/wZYF9dvUFt/contest/674660
int main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    int t;
    cin>>t;
    while(t--){
        // p1();
        // p2();
        // p3();
        // p4();
        // p5();
        // p6();
        // p7();
        // p8();
    }
    return 0;
}
```