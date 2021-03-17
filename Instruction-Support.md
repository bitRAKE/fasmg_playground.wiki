(work in progress)

### Base Includes:

Making sense of the instruction support within fasmg is a walk down x86 memory lane. Early on, advancement came in the form of a secondary floating-point processor (8087). The secondary chip was coupled with extensions to both over the years. We can see that in the first two groups below.
```
8086.inc
80186.inc -> 8086.inc
80286.inc -> 80186.inc
80386.inc
80486.inc -> 80386.inc

8087.inc
80287.inc -> 8087.inc
80387.inc -> 80287.inc

p5.inc -> 80486.inc, 80387.inc
p6.inc -> p5.inc

x64.inc -> 80387.inc ext/sse2.inc
```
### Map of x86 Extension Includes:
```
sse.inc		mmx.inc
sse2.inc	sse.inc
sse3.inc	sse2.inc
ssse3.inc	sse3.inc
sse4.1.inc	ssse3.inc
sse4.2.inc	sse4.1.inc
avx.inc		sse4.2.inc	xsave.inc
avx2.inc	avx.inc
```

#### avx512 addons (all linked to avx512f.inc -> avx2.inc)
```
	avx512_4vnniw
	avx512_bitalg
	avx512_ifma
	avx512_vbmi
	avx512_vbmi2
	avx512_vnni
	avx512_vpopcntdq
	avx512bw
	avx512cd
	avx512dq
	avx512er
	avx512pf
	avx512vl

avx512
	avx512f.inc	avx2.inc
	avx512cd.inc
	avx512vl.inc
	avx512bw.inc
	avx512dq.inc
	avx512_ifma.inc
	avx512_vbmi.inc
```
#### independent addons
```
smx
rdtscp
cet_ibt
hle
rdrand
rdseed
ptwrite
movdiri
fsgsbase
movdir64b
adx
xsave
rtm
vmx
cet_ss
mmx
mpx


bmi1	-> avx.inc
bmi2	-> bmi1.inc
f16c	-> avx.inc
fma	-> avx.inc


pclmulqdq -> AVX
	sse.inc

gfni -> AVX_512 or AVX
	sse.inc

aes -> AVX
	sse.inc
vaes -> AVX_512 or avx.inc
	aes.inc

vpclmulqdq -> AVX_512 or avx.inc
	pclmulqdq.inc
```