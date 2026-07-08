# Sum-of-N-numbers
#include &lt;iostream> using namespace std;  int sumN(int n){          int sum = 0;     for (int i =1; i&lt;=n; i++){         sum = sum + i ;     }      return sum; }   int main() {     int n;     cout &lt;&lt; "enter value of n = ";     cin >> n;     cout &lt;&lt; "sum is = "&lt;&lt; sumN(n) &lt;&lt; endl;            return 0;     }
