`package bcdb`

`import (`
    `"database/sql"`
    `"errors"`
    `log "github.com/Sirupsen/logrus"`
    `_ "github.com/lib/pq"`
    `"reflect"`
`)   `
    
`type DB struct {`
    `Db *sql.DB`
`}`

`var (`
    `String  reflect.Type`
    `Integer reflect.Type`
`)`
    
`func init() {`
    `String = reflect.TypeOf("string")`
    `Integer = reflect.TypeOf(-1)`
`}   `
    
`func Open(dbType string, connString string) (*DB, error) {`
    `var result DB`
    `db, err := sql.Open(dbType, connString)`
    `if err != nil {`
        `return nil, err`
    `}`
    `result.Db = db`
    `return &result, nil`
`}`
    
`func (db *DB) Close() {`
    `db.Db.Close()`
`}   `
    
`func (db *DB) GetAllRows(queryString string, types []reflect.Type, params []interface{}) ([]interface{}, error) {`
    `rows, err := db.Db.Query(queryString, params...)`
    `if err != nil {`
        `return nil, err`
    `}`
    `defer rows.Close()`
    `columnNames, err := rows.Columns()`
    `for index, columnName := range columnNames {`
        `log.Infof("columnName[%d]: %s", index, columnName)`
    `}`
    `if len(columnNames) != len(types) {`
        `return nil, errors.New("Invalid number of elements in Types array")`
    `}   `
    `result := make([]interface{}, 0, 1)`
    `for rows.Next() {`
        `row := make([]interface{}, len(columnNames))`
        `for n := 0; n < len(columnNames); n++ {`
            `var val interface{}`
            `row[n] = &val`
        `}`
        `err := rows.Scan(row...)`
        `if err != nil {`
            `return nil, err`
        `} `
`//              log.Printf("Row: %v", row)`
`//              log.Printf("Row (deref): %#v", row)`
        `targetRow := make(map[string]interface{})`
        `for n := 0; n < len(columnNames); n++ {`
            `ptr := row[n].(*interface{})`
            `targetRow[columnNames[n]] = reflect.ValueOf(*ptr).Convert(types[n])`
        `}`
`//      log.Printf("TargetRow: %v", targetRow)`
`//      log.Printf("TargetRow (deref): %#v", targetRow)`
        `result = append(result, targetRow)`
    `}`
    `return result, nil`
`}   `
