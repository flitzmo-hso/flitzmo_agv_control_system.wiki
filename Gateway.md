## Gateway Documentation

1. install flask
pip3 install flask

2. install flask mysqldb
pip3 install flask mysqldb



### Basic Code:

```bash
rom flask import Flask, jsonify
from flask_mysqldb import MySQL

#Setting app and MySQL User and Database → Watch DB!
app = Flask(__name__)
app.config['MYSQL_USER'] = 'testuser'
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_PASSWORD'] = 'testpw'
mysql = MySQL(app)

#Test on MainPage for check if Gateway is online
@app.route('/', methods=['GET'])
def index():
    return jsonify({'msg': "Welcome"})

#First Get Request with  Select on AGV Table
@app.route('/getAGV', methods=['GET'])
def getAGV():
    conn = mysql.connection
    cur = conn.cursor()
    cur.execute('select * from AGV.AGV')
    columns = [x[0] for x in cur.description]
    data = cur.fetchall()
    json_data=[]
    for result in data:
        json_data.append(dict(zip(columns, result))) 

    return jsonify(json_data)


#Setting API-Port and host
if __name__ == '__main__':
    app.run(host='127.0.0.1', port=8080, debug=True) 
```

