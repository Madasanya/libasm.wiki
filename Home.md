# Link Collection
## GCC vs. NASM
https://www.quora.com/What-is-the-difference-between-NASM-and-GCC-assembly-programming  

## NASM Tutorials
https://cs.lmu.edu/~ray/notes/nasmtutorial/  
https://www.nasm.us/doc/nasmdoc3.html#section-3.4.2 
https://www.cs.uaf.edu/2017/fall/cs301/reference/x86_64.html   
https://medium.com/@nadavlevy1000/functions-in-assembly-the-stack-34f5c1917a81  
https://userpages.cs.umbc.edu/chang/cs313.f04/nasmdoc/html/nasmdoci.html
https://stackoverflow.com/questions/2030366/what-do-the-brackets-mean-in-nasm-syntax-for-x86-asm  
https://www.ic.unicamp.br/~pannain/mc404/aulas/pdfs/Art%20Of%20Intel%20x86%20Assembly.pdf

## 64 bit x86 architecture and calling convention  
http://6.s081.scripts.mit.edu/sp18/x86-64-architecture-guide.html  
https://aaronbloomfield.github.io/pdr/book/x86-64bit-ccc-chapter.pdf  
https://www.cs.uaf.edu/2017/fall/cs301/reference/x86_64.html  
https://www.felixcloutier.com/x86/  
https://stackoverflow.com/questions/9268586/what-are-callee-and-caller-saved-registers

![image](https://github.com/user-attachments/assets/e3c4f0a3-aec3-4753-a06d-57ee592a5bc4)


## .s files
https://stackoverflow.com/questions/10285410/what-are-s-files  

## Intel vs. AT&T syntax
https://imada.sdu.dk/u/kslarsen/dm546/Material/IntelnATT.htm#:~:text=The%20direction%20of%20the%20operands,second%20operand%20is%20the%20destination.

## Position independent executable (PIE)
https://en.wikipedia.org/wiki/Position-independent_code  
https://stackoverflow.com/questions/47778099/what-is-no-pie-used-for  
https://adonis0147.github.io/post/hello_x86_64_assembly/  

## Struct size
https://stackoverflow.com/questions/1841863/size-of-struct-in-c

## Example (number comparison)
https://forum.nasm.us/index.php?topic=1754.0

# Advanced
## Macros
https://nasm.us/doc/nasmdoc4.html#section-4.5  
https://stackoverflow.com/questions/55072277/nasm-macro-local-label-as-parameter-to-another-macro  

## Effective addresses
https://www.tortall.net/projects/yasm/manual/html/nasm-effaddr.html  

## Syscalls
https://en.wikibooks.org/wiki/X86_Assembly/Interfacing_with_Linux#Via_dedicated_system_call_invocation_instruction   
https://filippo.io/linux-syscall-table/ 
https://stackoverflow.com/questions/71413587/why-is-malloc-considered-a-library-call-and-not-a-system-call  
https://www.quora.com/Is-malloc-a-system-call

## Errno
https://stackoverflow.com/questions/62046052/how-to-change-errno-value-in-asm-x64  
https://stackoverflow.com/questions/65628787/handling-errno-in-asm-x86-64  
https://stackoverflow.com/questions/65492192/perror-prints-unknown-error-number-instead-of-message-when-setting-errno

## Linked Lists
https://codereview.stackexchange.com/questions/45999/linux-nasm-assembly-linked-list-implementation  
https://codehost.wordpress.com/2011/07/29/59/

# Debugging
https://stackoverflow.com/questions/63188810/debugging-nasm-in-vs-code
https://stackoverflow.com/questions/72694342/gdb-does-not-load-source-lines-from-nasm  
https://stackoverflow.com/questions/5429137/how-to-print-register-values-in-gdb  
https://sourceware.org/gdb/current/onlinedocs/gdb.html/Registers.html  
https://unix.stackexchange.com/questions/297982/how-to-step-into-step-over-and-step-out-with-gdb  
```
gdbtui ./<executable name>
b <label>
layout regs
layout asm
```
```
print <register_name>
```
 


# Troubleshooting
## stack linking error
https://stackoverflow.com/questions/73435637/how-can-i-fix-usr-bin-ld-warning-trap-o-missing-note-gnu-stack-section-imp 

# To be sorted
https://stackoverflow.com/questions/54342324/how-can-i-compare-the-first-character-of-a-string-with-another-character-in-x86

## cmpsb  
https://faydoc.tripod.com/cpu/cmpsb.htm
http://vitaly_filatov.tripod.com/ng/asm/asm_000.17.html

## lea
https://stackoverflow.com/questions/1658294/whats-the-purpose-of-the-lea-instruction

## NEG
https://stackoverflow.com/questions/40516205/converting-a-negative-number-to-a-positive-number-in-assembly-x86  
https://www.ibm.com/docs/da/aix/7.2?topic=set-neg-negate-instruction  

## malloc in nasm
https://stackoverflow.com/questions/59697603/how-to-use-malloc-in-asm  

# Excursus

## make
https://www.gnu.org/software/make/manual/html_node/Canned-Recipes.html  
https://www.gnu.org/software/make/manual/html_node/Concept-Index.html#Concept-Index_cp_symbol-10


## Table Styling in Markdown

<style>
    .heatMap {
        width: 70%;
        text-align: center;
    }
    .heatMap th {
        background: grey;
        word-wrap: break-word;
        text-align: center;
    }
    .heatMap tr:nth-child(1) { background: red; }
    .heatMap tr:nth-child(2) { background: orange; }
    .heatMap tr:nth-child(3) { background: green; }
</style>

<div class="heatMap">

| Everything | in this table | is Centered | and the table will only take up 70% of the screen width | 
| -- | -- | -- | -- |
| This | is | a | Red Row |
| This | is | an | Orange Row |
| This | is | a | Green Row |

</div>