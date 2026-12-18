아래는 전체코드이다.

```python
#!/usr/bin/python3
from flask import Flask, request, render_template, make_response, redirect, url_for

app = Flask(__name__)

try:
    FLAG = open('./flag.txt', 'r').read()
except:
    FLAG = '[**FLAG**]'

users = {
    'guest': 'guest',
    'admin': FLAG
}

@app.route('/')
def index():
    username = request.cookies.get('username', None)
    if username:
        return render_template('index.html', text=f'Hello {username}, {"flag is " + FLAG if username == "admin" else "you are not admin"}')
    return render_template('index.html')

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'GET':
        return render_template('login.html')
    elif request.method == 'POST':
        username = request.form.get('username')
        password = request.form.get('password')
        try:
            pw = users[username]
        except:
            return '<script>alert("not found user");history.go(-1);</script>'
        if pw == password:
            resp = make_response(redirect(url_for('index')) )
            resp.set_cookie('username', username)
            return resp 
        return '<script>alert("wrong password");history.go(-1);</script>'

app.run(host='0.0.0.0', port=8000)
```

코드를 보고 알 수 있는 건 이 정도다.

1. 계정은 guest/guest, admin/FLAG 두 개다.
2. `index()`는 쿠키의 username이 "admin"일 때만 플래그를 보여준다.
3. admin 비밀번호가 FLAG라서 정상 로그인은 불가능하다.

```python
def login():
    if request.method == 'GET':
        return render_template('login.html')
    elif request.method == 'POST':
        username = request.form.get('username')
        password = request.form.get('password')
        try:
            pw = users[username]
        except:
            return '<script>alert("not found user");history.go(-1);</script>'
        if pw == password:
            resp = make_response(redirect(url_for('index')) )
            resp.set_cookie('username', username)
            return resp 
        return '<script>alert("wrong password");history.go(-1);</script>'
```

GET으로 /login에 접근하면 로그인 페이지가 나오고, POST로 보낸 아이디/비밀번호가 `users`에 있는 값과 같으면 쿠키값 username을 아이디로 설정해준다.

`index()`가 쿠키 값만 보고 admin을 판단하니, guest로 로그인한 뒤 쿠키를 admin으로 바꿔보자.

쿠키값을 바꿀 땐 확장프로그램을 사용하면 간단하다.
guest로 로그인해보면

![Guest_login](images/image-1.png)

Value값을 admin으로 바꾸고 왼쪽 저장버튼을 누르면 된다.

그러고 새로고침하면

![FLAG](images/image.png)