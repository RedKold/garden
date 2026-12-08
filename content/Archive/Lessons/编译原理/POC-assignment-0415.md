- `a = b[i] + c[j]`

```
			op		arg1	arg2	result
x=y[i]:		=[]		y		i		x
x[i]=y:		[]=		i		y		x

			__		op		arg1	arg2
x=y[i]:		0		=[]		y		i
			1		=		x		(0)			
x[i]=y:
			0		+		x		i
			1		[]=		(0)		y
```


```
			op		arg1	arg2	result
			*		i		8		t1
			=[]		b		t1		t2
			*		j		8		t3
			=[]		c		t3		t4
			+		t2		t4		t5
			= 		t5		_		a
```

```
			op		arg1	arg2	result
			*		b		c		t1		# b*c
			*		b		d		t2		# b*d
			-		t1		t2		t3		# b*c - b*d
			*		i		8		t4		# offset of a[i]
			[]=		t4		t3		a		# store
```


三元式表示

```
			__		op		arg1	arg2
			0		*		i		8
			1		=[]		b		(0)		
			2		*		j		8
			3		=[]		c		(2)
			4		+		(1)		(3)
			5		=		a		(4)
```

```
			__		op		arg1	arg2
			0		*		b		c
			1		*		b		d
			2		-		(0)		(1)
			3		*		i		8
			4		[]=		(3)		(2)		# a[i] = b*c - b*d
```