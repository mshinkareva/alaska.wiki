Check list

### 1. Check info url
```
curl "http://0.0.0.0:8091/info"
```
**Result:** info about app should be in response

### 2. POST /bear - create with full  data 
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_type": "BLACK",
  "bear_name": "mikhail",
  "bear_age": 17.5
}'
```
**Result: bear is created **

### 3. POST /bear - create without bear_type
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_name": "mikhail",
  "bear_age": 17.5
}'
```
**Result: Error. Pls fill all parameters**

### 4. POST /bear - create without bear_name
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_type": "BLACK",
  "bear_age": 17.5
}'
```
**Result: Error. Pls fill all parameters**

### 5. POST /bear - create without bear_age
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_type": "BLACK",
  "bear_name": "mikhail"
}'
```
**Result: Error. Pls fill all parameters**

### 6. POST /bear - create with null parameters
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{}'
```
**Result: Error. Pls fill all parameters**

### 7. POST /bear - create with incorrect bear_type
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_type": "1",
  "bear_name": "mikhail",
  "bear_age": 17.5
}'
```
**Result: bear could not be created**

### 8. POST /bear - create with incorrect bear_name
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_type": "BLACK",
  "bear_name": "1111",
  "bear_age": 17.5
}'
```
**Result: bear could not be created. Name should be alphabetical**

### 9. POST /bear - create with incorrect bear_age
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: text/plain; charset=utf-8' \
     -d $'{
  "bear_type": "BLACK",
  "bear_name": "Mike",
  "bear_age": "f"
}'
```
**Result: bear could not be created. Age should be numerical**

### 10. POST /bear - create with full data and type POLAR 
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_type": "POLAR",
  "bear_name": "mikhail",
  "bear_age": 17.5
}'
```
**Result: bear is created **

### 11. POST /bear - create with full data and type BROWN 
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_type": "BROWN",
  "bear_name": "mikhail",
  "bear_age": 17.5
}'
```
**Result: bear is created **

### 12. POST /bear - create with full data and type GUMMY 
```
curl -X "POST" "http://0.0.0.0:8091/bear" \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "bear_type": "GUMMY",
  "bear_name": "mikhail",
  "bear_age": 17.5
}'
```
**Result: bear is created **