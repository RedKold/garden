## 内容 1-词法分析实践

> Lexical Analysis

首先需要阅读 C--文法

only `INT, FLOAT, ID` 3 unit need us to write regex expression

Then we use Flex (Fast Lexical Analyzer Generator) to implement it .


 Flex files have a .l extension and follow a 3-part structure:
  - Definitions: C declarations (e.g., includes, macros)
  - Rules: Token patterns (regular expressions) → actions (C code to run when matched)
  - User Code: Main function or helper functions to call the scanner

3 parts are separated with `%%`, as 
```
{definition}
%%
{rules}
%%
{user subroutines}
```

- In the definition part, we often use the pattern:
```
name definition
```
- definition is any regex expression

- In the *rule* part, we have the format as 
	- `pattern {action}`
	- where `{action}` is a C code


A simple example:****
```c
/* calc_scanner.l */
 %{
 #include <stdio.h>
 #include <stdlib.h>

 // Token types for a calculator
 typedef enum {
     TOKEN_INT,    // Integer (e.g., 123)
     TOKEN_PLUS,   // +
     TOKEN_MINUS,  // -
     TOKEN_MUL,    // *
     TOKEN_DIV,    // /
     TOKEN_LPAREN, // (
     TOKEN_RPAREN, // )
     TOKEN_EOF     // End of input
 } TokenType;

 // Structure to hold token info (type + value)
 typedef struct {
     TokenType type;
     int value; // For integers only
 } Token;

 Token nextToken; // Global token to return to parser
 %}

 /* Definitions */
 DIGIT [0-9]
 INTEGER {DIGIT}+

 %%

 /* Rules */
 {INTEGER} {
     nextToken.type = TOKEN_INT;
     nextToken.value = atoi(yytext); // Convert string to integer
     return TOKEN_INT;
 }

 "+" { nextToken.type = TOKEN_PLUS; return TOKEN_PLUS; }
 "-" { nextToken.type = TOKEN_MINUS; return TOKEN_MINUS; }
 "*" { nextToken.type = TOKEN_MUL; return TOKEN_MUL; }
 "/" { nextToken.type = TOKEN_DIV; return TOKEN_DIV; }
 "(" { nextToken.type = TOKEN_LPAREN; return TOKEN_LPAREN; }
 ")" { nextToken.type = TOKEN_RPAREN; return TOKEN_RPAREN; }

 [ \t\n] { /* Ignore whitespace */ }

 . { printf("ERROR: Unknown character '%c'\n", yytext[0]); exit(1); }

 %%

 /* User Code */
 int main(void) {
     Token t;
     printf("Calculator Scanner (Ctrl+D to exit):\n");
     while ((t.type = yylex()) != TOKEN_EOF) {
         switch (t.type) {
             case TOKEN_INT: printf("Token: INT, Value: %d\n", nextToken.value); break;
             case TOKEN_PLUS: printf("Token: PLUS\n"); break;
             case TOKEN_MINUS: printf("Token: MINUS\n"); break;
             case TOKEN_MUL: printf("Token: MUL\n"); break;
             case TOKEN_DIV: printf("Token: DIV\n"); break;
             case TOKEN_LPAREN: printf("Token: LPAREN\n"); break;
             case TOKEN_RPAREN: printf("Token: RPAREN\n"); break;
         }
     }
     return 0;
 }
```

flex 和 bison 编译出来都是一份 C 语言的代码（本质上）
bison 源代码中目前对我们有用的只有 `yyparse()`，语法分析程序的输入是一个个的词法单元，所以我们还需要另一个专门返回词法单元的函数，正是 `yylex()`



> [!Question] How the grammar tree is formed?
> 语法树的形成过程主要分为以下几个阶段：                   
> 1. 词法分析（Lexical Analysis）：由 lexical.l       
> 实现，将源代码分解成标记（Token），如标识符（ID）、
> 整数（INT）、关键字（if,                            
> while）等，并记录每个标记的位置信息（行号）。       
> 2. 语法分析（Syntax Analysis）：由 syntax.y
> 实现，Bison 解析 Token 序列，根据语法规则（产生式） 
> 构建抽象语法树。核心机制是：                        
>   -
> 为每个非终结符和终结符定义语法树节点类型（TreeNode）
>   - 每个产生式规则配备语义动作（Semantic Actions）
>   - 当解析到匹配的 Token 序列时，执行对应的语义动作
> 1. 语法树构建（Tree Construction）：
>   - 使用 createTreeNode()
> 函数创建新节点，设置节点类型、名称、行号等属性
>   - 使用 addChild() 函数将子节点连接到父节点
>   - 节点之间通过 firstChild（第一个子节点）和
> nextSibling（下一个兄弟节点）指针形成多叉树结构
>   - 根节点是 program（程序）节点，包含所有外部定义
> 1. 节点类型：
>   - 程序结构：PROGRAM（程序）、EXT_DEF（外部定义）、
> FUN_DEC（函数声明）
>   - 类型和声明：SPECIFIER（类型说明符）、VAR_DEC（变
> 量声明）、PARAM_DEC（参数声明）
>   - 语句：STMT（语句）、COMP_ST（复合语句）
>   - 表达式：EXPR（表达式）、ASSIGNOP（赋值）、RELOP
> （关系运算）等
> 1. 示例：对于代码片段 int main() { return 0;
> }，会构建如下结构：
>   - PROGRAM 节点（根）
> 	  - EXT_DEF 节点（外部定义）
> 		  - SPECIFIER（类型：int）
> 	  - FUN_DEC（函数声明：main）
> 	  - COMP_ST（复合语句）
> 			  - STMT（语句）
> 				  - RETURN（return）
> 		  - EXPR（表达式）
> 					  - INT（值：0）
> 
> 这种结构直观地反映了代码的语法层次，为后续的语义分析
> （如类型检查、中间代码生成）奠定基础。

> [!Question] what is `$$`?
> /btw what is `$$`                               						 
> 在 Bison 语法分析器中，`$$` 是一个特殊的变量，表示当前产生式左边的非终结符的属性值。                      
> 具体来说：                                        
> - 在语法分析过程中，每个产生式都可以有语义动作      
> - `$$` 用于存储左侧非终结符的结果值                 
> - 在我们的代码中，我们使用 `$$` 来存储创建的语法树节点
> - 例如，在 program: extDefList 产生式中，`$$` 用于存储我们创建的代表整个程序的语法树节点
> 
>  Bison 使用这些变量来在语法分析过程中传递信息，这对于[]()构建语法树等任务至关重要。

`$$` 代表当前表达式求值的结果引用

> [!Note] 详细谈谈 `$$`
> yyparse 函数不仅维持一个状态栈，它还维持一个符号属性栈，当它执行 shift 动作时，它除了将相应的状态压入状态栈之外，还会将一个类型为 YYSTYPE （默认和 int 相同）、名为 yylval 的全局变量的数值压入到属性栈内，而在 reduce 动作时，可以用 **`$1`, `$2`, ... `$n`** 来引用属性栈的属性， reduce 动作不仅将相应的状态出栈，还会将同样数量的属性出栈，这些属性和 reduce 产生式的右边的符号是一一对应的，同时，用 `$$` 代表产生式左边的终结符，在 reduce 动作里可以设置 `$$` 的值，当执行 goto 动作时，除了将相应的状态入栈，还会将 ` $$ ` 入栈。

在 bison 中通过%union 定义一个联合体，作为属性值（承担语义的部分）的定义。我们这里添加了一个 `TreeNode*` 的定义

我们在 bison 中可以为 terminal 符号和 non-terminal 符号设置不同的属性
```c
// Token 定义（与 lexical.l 中保持一致）
// 使用不同的名称前缀以避免与 lexical.l 中的宏冲突
%token T_INT T_FLOAT T_ID T_SEMI T_COMMA T_ASSIGNOP T_RELOP T_PLUS T_MINUS T_STAR T_DIV
%token T_AND T_OR T_DOT T_NOT T_TYPE T_LP T_RP T_LB T_RB T_LC T_RC T_STRUCT T_RETURN T_IF T_ELSE T_WHILE
%token UMINUS  // 用于表示一元负号的优先级
```

## 内容 2-语法分析

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260325114952.png)
- **需要注意的是**，花括号括起来的语义动作并不总是需要跟在产生式体后，其位置代表处理的***时机***。如果放在前面，就是在这个产生式体之前做
- 更加灵活
- 甚至在产生体中间插入花括号也是可以的



## Tutorial
- 编译器无法做到完美，提供的错误处理都是启发式的错误处理（换句话说，猜）
- 使用者希望预测分析器能够进行恢复处理后继续语法分析过程，以便在分析中找到更多的语法错误
- maybe useful
	- 栈里面的符号
	- 待分析的符号




### 错误处理模式

#### 恐慌模式
**基本思想**
- 忽略输入中的一些符号，直到出现由设计者选定的某个同步词法单元
- **解释**
	- 语法分析过程总是试图在输入前缀中找到和某个非终结符号对应的串，出现错误表明已经不可能找到对应这个非终结符号（程序结构）的串了
- **同步词法单元**(synchronizing token) is the sign of end of program

- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260325113617.png)
- **重点依靠**: $\mathrm{FOLLOW}(A)$


- 查询 $\mathrm{ACTION}$ 表也可能发生报错条目
	- 从栈顶向下扫描，找到状态 $s$，$s$ 有一个对应某个非终结符号 $A$ 的 $\mathrm{GOTO}$ 目标（$s$ 之上的状态被丢弃）
	- 在输入中丢弃一些符号，until 一个可以跟在 A 之后的符号 $b$ (不丢弃 $b$)，并将 $\mathrm{GOTO}(s,A)$ 压栈
	- **基本思想**：假定当前试图归约到A但碰到了语法错误，因此设法扫描完包含语法错误的A的子串，假装找到了A的一个实例

yacc 的冲突处理
- 缺省处理办法
- 归约/移入冲突：总是移入（悬空 else 可以解决）
- 归约/归约冲突