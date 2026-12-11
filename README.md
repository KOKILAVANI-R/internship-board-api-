# Internship board API

REST API for the internship board: Express, SQLite and a predictable JSON envelope.

## Run it on your computer
Needs Node.js 22.13 or newer (`node --version`).
```
npm install
npm run seed
npm start            # http://localhost:4000/api/internships
```
The schema is in `db/schema.sql` and the seed data in `data/internships.json`.

## Endpoints
| Method | Path | Success | Errors |
|---|---|---|---|
| GET | `/api/health` | 200 | |
| GET | `/api/internships?q=&domain=&mode=&page=&pageSize=` | 200 | 400 |
| GET | `/api/internships/:id` | 200 | 404 |
| POST | `/api/internships` | 201 + `Location` | 400, 409 |
| PATCH | `/api/internships/:id` | 200 | 400, 404 |
| DELETE | `/api/internships/:id` | 204 | 404 |

Field rules are in `api_contract.md`. More requests are in `requests.http` and `curl_examples.sh`.

## Example responses
`GET /api/internships?q=SQL&pageSize=1` → 200
```json
{"status":"ok","data":[{"id":"INT-102","title":"API Engineering Intern","domain":"Full Stack Development","mode":"Hybrid","location":"Pune","skills":["Node.js","SQL","Testing"],"openings":2,"duration_weeks":12,"apply_by":"2027-02-03","applications_open":true,"summary":"Build and test features for the learning platform that volunteers and students use every week.","team":"Learning Platform","organisation":"Tarang Learning Collective"}],"pagination":{"page":1,"pageSize":1,"total":6,"totalPages":6}}
```
`GET /api/internships/INT-999` → 404
```json
{"status":"error","error":{"code":"NOT_FOUND","message":"No internship with that id"}}
```
`POST /api/internships` with a bad title and mode → 400
```json
{"status":"error","error":{"code":"VALIDATION_ERROR","message":"Some fields are not valid","details":[{"field":"title","message":"3-80 characters"},{"field":"mode","message":"One of: Remote, Hybrid, On-site"}]}}
```

## Tests
```
npm test
```
tests 13,pass 13,fail 0

## Decisions and limits
- All request values reach SQL through `?` placeholders; column names come from a fixed list.
- Search checks each skill separately (`json_each`), and treats `%` and `_` as ordinary characters. Case is ignored for English (ASCII) letters only.
- Text is trimmed before saving. Unknown fields are rejected.
- No authentication or rate limiting, so anyone who can reach the API can change data. Add these before deploying it.
