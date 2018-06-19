# Notebook

You can save code in the folder ``_\notebook\`` and the precompiler will import it if you write a line with ``@fileName arglist``, the i-th element in argument list will replace all ``%i`` found in ``_notebook\fileName.txt``. This is best explained with an example: 

File ``_notebook\modari.txt``:
```C++
#define M int(%0)
#define add(a,b) (((a)+(b))%M)
#define sub(a,b) (((a)+M-(b))%M)
#define mul(a,b) int(ll(a)*(ll)b%ll(M))
```

File ``$task\main.cpp``:
```C++
#include <bits/stdc++.h>
using namespace std;
@modari 1e9+7

int main() {
    int a, b;
    cin >> a >> b;
    cout << (a+b) << endl;
    return 0;
}

```

File ``$task\main.cpp`` after running precompiler:
```C++
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define M int(1e9+7)
#define add(a,b) (((a)+(b))%M)
#define sub(a,b) (((a)+M-(b))%M)
#define mul(a,b) int(ll(a)*(ll)b%ll(M))

int main() {
    int a, b;
    cin >> a >> b;
    cout << (a+b) << endl;
    return 0;
}
```

## Defines

You can list defines at ``_\defines.txt`` and the precompiler will add them if you are using them but didn't define them. For example:

File ``_\defines.txt``:
```
move mmmmove
pb push_back
mk make_pair
fst first
snd second
```

File ``$task\main.cpp``:
```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
	vector<int> v;
	v.pb(4);
	pair<int,double> p = mp(1,3.14159);
    return 0;
}
```

File ``$task\main.cpp`` after running precompiler:
```C++
#include <bits/stdc++.h>
#define pb push_back
using namespace std;

int main() {
	vector<int> v;
	v.pb(4);
	pair<int,double> p = mp(1,3.14159);
    return 0;  
}
```


## Shortcuts

You can define code shortcuts in ``_\shortcuts.txt``. Shortcuts can include arguments, the i-th argument is referenced as ``%i``. A shortcut is defined:
```
shortcutname(nargs) code_to_insert
```

Example:

File ``_\shurtcuts.txt``:
```
rep(0) for ( int i = 0; i < n; ++i )
rep(1) for ( int i = 0; i < %0; ++i )
rep(2) for ( int %0 = 0; %0 < %1; ++%0 )
```

File ``$task\main.cpp``:
```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
	int n, m;
	cin >> n >> m;
	vector<int> a ( n );
	rep(n)
		cin >> a[i];
	rep()
		rep(j,m)
			a[i] += j;
    return 0;
}
```

File ``$task\main.cpp`` after running precompiler:
```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
	int n, m;
	cin >> n >> m;
	vector<int> a ( n );
	for ( int i = 0; i < n; ++i )
		cin >> a[i];
	for ( int i = 0; i < n; ++i )
		for ( int j = 0; j < m; ++j )
			a[i] += j;
    return 0;
}
```