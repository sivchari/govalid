# Benchmark Results

Performance comparison between govalid and popular Go validation libraries.

## Latest Results

**Benchmarked on:** 2026-12-21  
**Platform:** Linux 7.0.0-1024-azure x86_64  
**Go version:** go1.25.6

## Raw Benchmark Data

```
BenchmarkGoValidAlpha-4                    	61862713	        18.61 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundAlpha-4               	 2955874	       405.9 ns/op	       0 B/op	       0 allocs/op
BenchmarkAsaskevichGovalidatorAlpha-4      	10936612	       110.0 ns/op	       0 B/op	       0 allocs/op
BenchmarkGookitValidateAlpha-4             	   69150	     17153 ns/op	   16815 B/op	      97 allocs/op
BenchmarkGoValidCELConcurrent-4            	276358825	         4.436 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidCELMultipleExpressions-4   	120784194	         9.917 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidCELBasic-4                 	122387982	         9.805 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidCELCrossField-4            	173940549	         6.897 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidCELStringLength-4          	1000000000	         1.000 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidCELNumericComparison-4     	585892107	         2.110 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidEmail-4                    	17952801	        66.27 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundEmail-4               	 1000000	      1031 ns/op	      88 B/op	       5 allocs/op
BenchmarkGoValidatorEmail-4                	 1504276	       800.8 ns/op	       0 B/op	       0 allocs/op
BenchmarkGookitValidateEmail-4             	   87690	     13659 ns/op	   15722 B/op	      74 allocs/op
BenchmarkGoValidEnum-4                     	100000000	        10.63 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidGT-4                       	270542648	         4.478 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundGT-4                  	11820979	       100.4 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidatorGT-4                   	13325523	        89.70 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidGTE-4                      	268914421	         4.541 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundGTE-4                 	11973436	        99.88 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidIPV4-4                     	30967873	        38.85 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundIPV4-4                	10501683	       112.7 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidIPV6-4                     	12570684	        95.92 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundIPV6-4                	 6657981	       178.7 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidLength-4                   	100000000	        11.08 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundLength-4              	11781638	       104.2 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidatorLength-4               	 5022098	       236.2 ns/op	      32 B/op	       2 allocs/op
BenchmarkGookitValidateLength-4            	   93704	     12787 ns/op	   15600 B/op	      78 allocs/op
BenchmarkGoValidLT-4                       	250531560	         4.812 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundLT-4                  	11726266	       101.4 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidLTE-4                      	281523105	         4.252 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundLTE-4                 	11839102	       100.1 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidMaxItems-4                 	100000000	        10.14 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundMaxItems-4            	 9443270	       126.3 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidMaxLength-4                	44349756	        27.33 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundMaxLength-4           	10095568	       117.4 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidatorMaxLength-4            	 4533615	       264.1 ns/op	      32 B/op	       2 allocs/op
BenchmarkGookitValidateMaxLength-4         	   91191	     13045 ns/op	   15632 B/op	      80 allocs/op
BenchmarkGoValidMinItems-4                 	94142101	        13.22 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundMinItems-4            	 9785173	       125.7 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidMinLength-4                	46514384	        31.18 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundMinLength-4           	10808475	       110.1 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidatorMinLength-4            	 4423057	       269.3 ns/op	      32 B/op	       2 allocs/op
BenchmarkGoValidNumeric-4                  	98345242	        11.89 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundNumeric-4             	15219680	        78.32 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidatorNumeric-4              	 9358136	       128.4 ns/op	       0 B/op	       0 allocs/op
BenchmarkGookitValidateNumeric-4           	   90622	     13250 ns/op	   15533 B/op	      76 allocs/op
BenchmarkGoValidRequired-4                 	130124062	         9.225 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundRequired-4            	 8947087	       130.2 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidatorRequired-4             	817845034	         1.472 ns/op	       0 B/op	       0 allocs/op
BenchmarkGookitValidateRequired-4          	   97230	     12345 ns/op	   15472 B/op	      72 allocs/op
BenchmarkGoValidURL-4                      	18484076	        63.66 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundURL-4                 	 2418688	       494.5 ns/op	     144 B/op	       1 allocs/op
BenchmarkGoValidatorURL-4                  	  109726	     10949 ns/op	     146 B/op	       1 allocs/op
BenchmarkGookitValidateURL-4               	   90214	     13503 ns/op	   15641 B/op	      75 allocs/op
BenchmarkGoValidUUID-4                     	23967754	        48.71 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoPlaygroundUUID-4                	 3197743	       372.2 ns/op	       0 B/op	       0 allocs/op
BenchmarkGoValidatorUUID-4                 	 4302457	       279.3 ns/op	       0 B/op	       0 allocs/op
BenchmarkGookitValidateUUID-4              	   89065	     13447 ns/op	   15501 B/op	      74 allocs/op
```

## Performance Comparison

| Validator | govalid | go-playground | vs go-playground | asaskevich/govalidator | vs asaskevich | gookit/validate | vs gookit |
|-----------|---------|---------------|------------------|----------------------|---------------|----------------|----------|
| LTE | 4.252 / 0 allocs | 100.1 / 0 allocs | **23.5x** | N/A | N/A | N/A | N/A |
| Enum | 10.63 / 0 allocs | N/A | N/A | N/A | N/A | N/A | N/A |
| Email | 66.27 / 0 allocs | 1031 / 88 B / 5 allocs | **15.6x** | 800.8 / 0 allocs | **12.1x** | 13659 / 15722 B / 74 allocs | **206.1x** |
| GTE | 4.541 / 0 allocs | 99.88 / 0 allocs | **22.0x** | N/A | N/A | N/A | N/A |
| MinLength | 31.18 / 0 allocs | 110.1 / 0 allocs | **3.5x** | 269.3 / 32 B / 2 allocs | **8.6x** | N/A | N/A |
| UUID | 48.71 / 0 allocs | 372.2 / 0 allocs | **7.6x** | 279.3 / 0 allocs | **5.7x** | 13447 / 15501 B / 74 allocs | **276.1x** |
| MaxItems | 10.14 / 0 allocs | 126.3 / 0 allocs | **12.5x** | N/A | N/A | N/A | N/A |
| MaxLength | 27.33 / 0 allocs | 117.4 / 0 allocs | **4.3x** | 264.1 / 32 B / 2 allocs | **9.7x** | 13045 / 15632 B / 80 allocs | **477.3x** |
| LT | 4.812 / 0 allocs | 101.4 / 0 allocs | **21.1x** | N/A | N/A | N/A | N/A |
| MinItems | 13.22 / 0 allocs | 125.7 / 0 allocs | **9.5x** | N/A | N/A | N/A | N/A |
| Alpha | 18.61 / 0 allocs | 405.9 / 0 allocs | **21.8x** | 110.0 / 0 allocs | **5.9x** | 17153 / 16815 B / 97 allocs | **921.7x** |
| Required | 9.225 / 0 allocs | 130.2 / 0 allocs | **14.1x** | 1.472 / 0 allocs | **0.2x** | 12345 / 15472 B / 72 allocs | **1338.2x** |
| IPV4 | 38.85 / 0 allocs | 112.7 / 0 allocs | **2.9x** | N/A | N/A | N/A | N/A |
| Length | 11.08 / 0 allocs | 104.2 / 0 allocs | **9.4x** | 236.2 / 32 B / 2 allocs | **21.3x** | 12787 / 15600 B / 78 allocs | **1154.1x** |
| IPV6 | 95.92 / 0 allocs | 178.7 / 0 allocs | **1.9x** | N/A | N/A | N/A | N/A |
| URL | 63.66 / 0 allocs | 494.5 / 144 B / 1 allocs | **7.8x** | 10949 / 146 B / 1 allocs | **172.0x** | 13503 / 15641 B / 75 allocs | **212.1x** |
| Numeric | 11.89 / 0 allocs | 78.32 / 0 allocs | **6.6x** | 128.4 / 0 allocs | **10.8x** | 13250 / 15533 B / 76 allocs | **1114.4x** |
| GT | 4.478 / 0 allocs | 100.4 / 0 allocs | **22.4x** | 89.70 / 0 allocs | **20.0x** | N/A | N/A |

## CEL Expression Validation (govalid Exclusive)

| CEL Validator | govalid (ns/op) | Allocations |
|---------------|-----------------|-------------|
| CELConcurrent | 4.436 | 0 allocs |
| CELMultipleExpressions | 9.917 | 0 allocs |
| CELBasic | 9.805 | 0 allocs |
| CELCrossField | 6.897 | 0 allocs |
| CELStringLength | 1.000 | 0 allocs |
| CELNumericComparison | 2.110 | 0 allocs |

CEL (Common Expression Language) support allows complex runtime expressions with near-zero overhead.

## Running Benchmarks

```bash
# Update all benchmark documentation
make sync-benchmarks

# Run benchmarks manually
cd test
go test ./benchmark/ -bench=. -benchmem -benchtime=10s

# Run specific validator benchmarks
go test ./benchmark/ -bench=BenchmarkGoValid{ValidatorName} -benchmem
```
