아래는 전체코드이다.

```python
#!/usr/bin/python3
from flask import Flask, request, render_template
import re

app = Flask(__name__)

try:
    FLAG = open("./flag.txt", "r").read()       # flag is here!
except:
    FLAG = "[**FLAG**]"

@app.route("/", methods = ["GET", "POST"])
def index():
    input_val = ""
    if request.method == "POST":
        input_val = request.form.get("input_val", "")
        m = re.match(r'dr\w{5,7}e\d+am@[a-z]{3,7}\.\w+', input_val)
        if m:
            return render_template("index.html", pre_txt=input_val, flag=FLAG)
    return render_template("index.html", pre_txt=input_val, flag='?')

app.run(host="0.0.0.0", port=8000)
```
이 코드에서 알 수 있는 점은
1. 입력받은걸 POST로 input_val에 저장된다
2. input_val가 'dr\w{5,7}e\d+am@[a-z]{3,7}\.\w+' 이걸 충족하면 FLAG값을 얻을 수 있다.

자 그럼 m = re.match(r'dr\w{5,7}e\d+am@[a-z]{3,7}\.\w+', input_val) 이 부분 잘보자.

해석해보자면
- `dr` : dr 그대로
- `\w{5,7}` : 영문/숫자/_ 5~7자
- `e` : e 그대로
- `\d+` : 숫자 1개 이상
- `am@` : am@ 그대로
- `[a-z]{3,7}` : 소문자 3~7자
- `\.` : . 그대로
- `\w+` : 영문/숫자/_ 1자 이상

이 조건을 충족하는건
``` dr12345e6am@abc.d ```
사실 조건을 충족하는 문자열은 많이 있다. 구한 문자열을 입력해보면

![FLAG](images/image-2.png)