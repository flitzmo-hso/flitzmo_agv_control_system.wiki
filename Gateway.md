## Gateway Documentation

1. install flask
pip3 install flask

2. install flask mysqldb
pip3 install flask mysqldb



### Basic Code:

from flask import Flask, jsonify <br/>
from flask_mysqldb import MySQL<br/>
<br/>
_**#Setting app and MySQL User and Database → Watch DB!**_
<br/>
app = Flask(__name__) <br/>
app.config['MYSQL_USER'] = 'testuser' <br/>
app.config['MYSQL_HOST'] = 'localhost' <br/>
app.config['MYSQL_PASSWORD'] = 'testpw' <br/>
mysql = MySQL(app) <br/>

<br/><br/>
_**#Test on MainPage for check if Gateway is online**_ <br/>
@app.route('/', methods=['GET']) <br/>
def index(): <br/>
    return jsonify({'msg': "Welcome"}) <br/>
<br/><br/>

_**#First Get Request with  Select on AGV Table**_ <br/>
@app.route('/getAGV', methods=['GET']) <br/>
def getAGV(): <br/>
    conn = mysql.connection <br/>
    cur = conn.cursor() <br/>
    cur.execute('select * from AGV.AGV') <br/>
    columns = [x[0] for x in cur.description] <br/>
    data = cur.fetchall() <br/>
    json_data=[] <br/>
    for result in data: <br/>
        json_data.append(dict(zip(columns, result)))<br/>
<br/><br/>

    return jsonify(json_data) <br/>


_**#Setting API-Port and host**_ <br/>
if __name__ == '__main__': <br/>
    app.run(host='127.0.0.1', port=8080, debug=True) <br/>
