Current Results for 6.2 build 6207
ctest -R CMP
189 apparent test failures out of 1567

## Triage of the Test Failures

### Invalid Code
* class_assign_1.f08 (WHY?)

### NAG Compiler Errors

### Uncertain
#### [F03] non-allocatable, non-pointer explicit shape polymorphic dummy array
* class_to_type_1.f03
#### [F08] Coarrays
* coarray/alloc_comp_5.f90
* coarray/atomic_1.f90
* coarray/atomic_2.f90
* coarray/codimension.f90
* coarray/collectives_1.f90
* coarray/collectives_2.f90
* coarray/collectives_3.f90
* coarray/collectives_4.f90
* coarray/dummy_1.f90
* coarray/event_1.f90
* coarray/event_2.f90
* coarray/event_3.f08
* coarray/event_4.f08
* coarray/failed_images_2.f08
* coarray/get_array.f90
* coarray/image_index_2.f90
* coarray/image_status_2.f08
* coarray/lib_realloc_1.f90
* coarray/lock_2.f90
* coarray/move_alloc_1.f90
* coarray/poly_run_2.f90
* coarray/poly_run_3.f90
* coarray/ptr_comp_1.f08
* coarray/ptr_comp_2.f08
* coarray/ptr_comp_4.f08
* coarray/send_array.f90
* coarray/send_char_array_1.f90
* coarray/sendget_array.f90
* coarray/stopped_images_2.f08
* coarray/subobject_1.f90

### Unsupported Language Features
#### Submodules [F03]
* associate_28.f90
* submodule_1.f08 
* submodule_2.f08 
* submodule_7.f08 
* submodule_8.f08 
* submodule_11.f08
* submodule_15.f08
* submodule_17.f08
* submodule_18.f08
* submodule_27.f08
* submodule_28.f08
* submodule_29.f08
* submodule_30.f08
* submodule_31.f08

#### Internal procedures as specific procedures for a generic [F08]
* bessel_1.f90 (incidental)

#### Assumed Rank [F08]
* assumed_rank_7.f90
* assumed_rank_bounds_1.f90
* assumed_rank_bounds_2.f90
* unlimited_polymorphic_1.f03
* sizeof_4.f90

### GFortran Language Extensions
#### Intrinsic Functions
* backtrace_1.f90 (backtrace)
* boz_11.f90 (complex, *not the type*)
* c_sizeof_1.f90 (sizeof)
* class_allocate_19.f03 (log, sizeof)
* 

#### Other extentions
* blockdata_1.f90 (blank common initialization)


### Implementation Details