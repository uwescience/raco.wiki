
This library generates relational algebra query plans from datalog programs, and translates query plans into executable code.

<pre>
dlog = RACompiler()

query = """
A(x) :- R(x,y), S(y,z)
""" 
dlog.fromDatalog(query)

# show the logical plan
print dlog.logicalplan

dlog.optimize(target=CAlgebra, eliminate_common_subexpressions=True)

# show the physical plan in the target language
print dlog.physicalplan

# generate code in the target language
code = dlog.compile()
print code
</pre>
