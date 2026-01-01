classDiagram
    class Token {
        -TokenType type
        -string lexeme
        -int line
        -int column
        +Token()
        +Token(TokenType, string, int, int)
        +toString() string
    }

    class Lexer {
        -string source
        -size_t position
        -size_t line
        -size_t column
        -char currentChar
        -unordered_map~string, TokenType~ keywords
        +Lexer(const string&)
        +nextToken() Token
        +tokenize() vector~Token~
    }

    class Value {
        -ValueType type
        -union { bool, int, double }
        +Value()
        +Value(bool)
        +Value(int)
        +Value(double)
        +getType() ValueType
        +getTypeString() string
        +getBool() bool
        +getInt() int
        +getDecimal() double
        +isBool() bool
        +isInteger() bool
        +isDecimal() bool
        +isNumeric() bool
        +toString() string
        +operator+(Value) Value
        +operator-(Value) Value
        +operator*(Value) Value
        +operator/(Value) Value
        +operator%(Value) Value
        +operator&&(Value) Value
        +operator||(Value) Value
        +operator!() Value
        +operator==(Value) Value
        +operator!=(Value) Value
        +operator<(Value) Value
        +operator<=(Value) Value
        +operator>(Value) Value
        +operator>=(Value) Value
    }

    class SymbolEntry {
        -string name
        -Value value
        -bool isConst
        +SymbolEntry()
        +SymbolEntry(string, Value, bool)
    }

    class SymbolTable {
        -unordered_map~string, SymbolEntry~ table
        +SymbolTable()
        +insert(string, Value, bool) bool
        +update(string, Value) bool
        +lookup(string) Value*
        +exists(string) bool
        +toString() string
    }

    class ASTNode {
        <<abstract>>
        +evaluate(SymbolTable&) Value
        +toString() string
    }

    class LiteralNode {
        -Value value
        +LiteralNode()
        +LiteralNode(Value)
        +evaluate(SymbolTable&) Value
        +toString() string
    }

    class VariableNode {
        -string name
        +VariableNode()
        +VariableNode(string)
        +evaluate(SymbolTable&) Value
        +toString() string
    }

    class BinaryOpNode {
        -TokenType op
        -unique_ptr~ASTNode~ left
        -unique_ptr~ASTNode~ right
        +BinaryOpNode()
        +BinaryOpNode(TokenType, unique_ptr~ASTNode~, unique_ptr~ASTNode~)
        +evaluate(SymbolTable&) Value
        +toString() string
    }

    class UnaryOpNode {
        -TokenType op
        -unique_ptr~ASTNode~ operand
        +UnaryOpNode()
        +UnaryOpNode(TokenType, unique_ptr~ASTNode~)
        +evaluate(SymbolTable&) Value
        +toString() string
    }

    class AssignmentNode {
        -string name
        -unique_ptr~ASTNode~ value
        +AssignmentNode()
        +AssignmentNode(string, unique_ptr~ASTNode~)
        +evaluate(SymbolTable&) Value
        +toString() string
    }

    class Parser {
        -vector~Token~ tokens
        -size_t current
        -Token currentToken
        -vector~string~ productions
        -OutputMode outputMode
        +Parser(vector~Token~, OutputMode)
        +parse() unique_ptr~ASTNode~
        +getProductions() vector~string~
        +printProductions() void
    }

    class DesktopCalculator {
        -SymbolTable symbolTable
        -OutputMode outputMode
        +DesktopCalculator()
        +run() void
        -printHelp() void
        -processCommand(string) bool
        -printResult(Value, vector~string~) void
    }

    %% 枚举类型
    class TokenType {
        <<enumeration>>
        IDENTIFIER
        TRUE
        FALSE
        INTEGER
        DECIMAL
        LPAREN
        RPAREN
        UNARY_PLUS
        UNARY_MINUS
        LOGICAL_NOT
        MULTIPLY
        DIVIDE
        MODULO
        PLUS
        MINUS
        LT
        LE
        GT
        GE
        EQ
        NEQ
        LOGICAL_AND
        LOGICAL_OR
        ASSIGN
        SEMICOLON
        END
        ERROR
    }

    class ValueType {
        <<enumeration>>
        BOOL
        INTEGER
        DECIMAL
        VOID
        ERROR
    }

    class OutputMode {
        <<enumeration>>
        DEFAULT
        TYPE_VALUE
        INDUCTION
        SYMBOLS
    }

 
