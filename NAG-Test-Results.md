2 Mar 2018: Current results  for `ctest -R CMP` using NAG 6.2 build 6207

    189 apparent test failures out of 1567

## Triage of the Test Failures
Here is a break down of the test failures and their cause.
### Invalid Code
* class_assign_1.f08 ([#7](https://github.com/nncarlson/gfortran.dg/issues/7))
* defined_assignment_5.f90 ([#8](https://github.com/nncarlson/gfortran.dg/issues/8), [PR84093](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84093))
* extends_2.f03 ([#8](https://github.com/nncarlson/gfortran.dg/issues/8), [PR84093](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84093))
* ieee/ieee_8.f90 ([#21](https://github.com/nncarlson/gfortran.dg/issues/21))
* impl_do_var_data.f90 ([#18](https://github.com/nncarlson/gfortran.dg/issues/18))
* pdt_20.f03 ([#20](https://github.com/nncarlson/gfortran.dg/issues/10), [PR84119](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84119))
* pdt_22.F03 ([#19](https://github.com/nncarlson/gfortran.dg/issues/19), [PR84143](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84143))
* pdt_23.F03 ([#12](https://github.com/nncarlson/gfortran.dg/issues/12), [PR84143](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84143); [#11](https://github.com/nncarlson/gfortran.dg/issues/11), [PR84120](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84120))
* pdt_27.f03 ([#13](https://github.com/nncarlson/gfortran.dg/issues/13))
* pdt_3.f03 ([#11](https://github.com/nncarlson/gfortran.dg/issues/11), [PR84120](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84120))
* pdt_5.f03 ([#15](https://github.com/nncarlson/gfortran.dg/issues/15), [PR84122](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84122))
* proc_ptr_comp_45.f90 ([#23](https://github.com/nncarlson/gfortran.dg/issues/23))

### NAG Compiler Errors
* dtio_8.f90 ([reported test case](https://github.com/nncarlson/fortran-compiler-tests/blob/master/nag-bugs/nag-20180204d.f90))
* dtio_9.f90 ([reported test case](https://github.com/nncarlson/fortran-compiler-tests/blob/master/nag-bugs/nag-20180204e.f90))
* extends_4.f03 ([reported test case](https://github.com/nncarlson/fortran-compiler-tests/blob/master/nag-bugs/nag-20180203c.f90))
* interface_12.f90 ([reported test case](https://github.com/nncarlson/fortran-compiler-tests/blob/master/nag-bugs/nag-20180203e.f90))
* pdt_25.f03 ([reported test case](https://github.com/nncarlson/fortran-compiler-tests/blob/master/nag-bugs/nag-20180205b.f90))
* proc_ptr_comp_pass_5.f90 ([reported test case](https://github.com/nncarlson/fortran-compiler-tests/blob/master/nag-bugs/nag-20180204a.f90))
* typebound_call_10.f03 ([reported test case](https://github.com/nncarlson/fortran-compiler-tests/blob/master/nag-bugs/nag-20180204a.f90))

### Undecided
#### [F03] non-allocatable, non-pointer explicit shape polymorphic dummy array
NAG rejects, and I'm inclined to agree. Requires more study of the standard. See [#25](https://github.com/nncarlson/gfortran.dg/issues/25).
* class_to_type_1.f03
* finalize_15.f90
* type_to_class_1.f03
* unlimited_polymorphic_18.f90

#### Polymorphic variable in namelist
I see no prohibition in the standard, but NAG objects. See [#26](https://github.com/nncarlson/gfortran.dg/issues/26).
* dtio_27.f90
* dtio_30.f90

#### [F08] Coarrays
I'm unclear on NAG's level of support of coarrays.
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

### Unsupported Standard Fortran Features
#### [F03] Pointer function function result
* proc_ptr_12.f90
* proc_ptr_47.f90
* proc_ptr_result_1.f90
* proc_ptr_result_3.f90
* proc_ptr_result_6.f90
* proc_ptr_result_7.f90
* result_in_spec_1.f90

#### [F08] Submodules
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

#### [F08] Internal procedures as specific procedures for a generic
* bessel_1.f90 (INCIDENTAL)
* erfc_scaled_1.f90 (INCIDENTAL)
* func_result_6.f90
* generic_25.f90
* hypot_1.f90
* ieee/ieee_2.f90 (INCIDENTAL)

#### [F08] Recursive allocatable components
* pdt_14.f03 (INCIDENTAL)
* recursive_alloc_comp_1.f08
* recursive_alloc_comp_2.f08
* recursive_alloc_comp_3.f08
* recursive_alloc_comp_4.f08

#### [F08] Pointer initialization/Pointer function result as LHS
* pointer_init_3.f90
* pointer_init_4.f90
* pointer_init_5.f90
* pointer_init_8.f90
* ptr_func_assign_1.f08
* ptr_func_assign_3.f08
* typebound_proc_23.f90

#### [F15] Assumed Rank
* assumed_rank_7.f90
* assumed_rank_bounds_1.f90
* assumed_rank_bounds_2.f90
* pr84088.f90 (also assumed type)
* unlimited_polymorphic_1.f03
* sizeof_4.f90

### Unsupported GFortran Language Extensions
#### Intrinsic Functions
* and_or_xor.f90 (and, or, xor logical functions)
* backtrace_1.f90 (backtrace)
* boz_11.f90 (complex intrinsic)
* c_sizeof_1.f90 (sizeof)
* class_allocate_19.f03 (log, sizeof)
* complex_intrinsic_1.f90 (complex intrinsic)
* dfloat_1.f90 (dfloat)
* fgetc_1.f90 (fgetc, fputc)
* fgetc_2.f90 (fgetc, fputc)
* float_1.f90 (generic float)
* flush_1.f90 (flush)
* fseek.f90 (fseek, ftell)
* ftell_1.f90 (fseek, ftell)
* ftell_2.f90 (fseek, ftell)
* ftell_2.f90 (fseek, ftell)
* g77/cabs.f (dcmplx, zabs)
* g77/dcomplex.f (dcmplx)
* g77/intrinsic-unix-bessel.f (generic special functions)
* g77/intrinsic-unix-erf.f (generic special functions)
* gamma_1.f90 (generic special functions)
* getenv_1.f90 (getenv)
* inquire_10.f90 (getcwd)
* integer_exponentiation_2.f90 (gee_i)
* isnan_1.f90 (isnan)
* itime_idate_1.f (itime, idate)
* list_read_9.f90 (fputc)
* loc_1.f90 (loc)
* malloc_free_1.f90 (malloc, free)
* maxlocval_2.f90 (isnan)
* maxlocval_4.f90 (isnan)
* minlocval_1.f90 (isnan)
* minlocval_4.f90 (isnan)
* namelist_42.f90 (isnan)
* namelist_43.f90 (isnan)
* nan_6.f90 (isnan)
* nearest_3.f90 (isnan)
* open_errors.f90 (chmod, getuid)
* open_new.f90 (unlink)
* pointer_array_8.f90 (loc)
* pr78092.f90 (sizeof)
* proc_ptr_1.f90 (complex intrinsic)
* read_dir.f90 (system)
* sizeof.f90 (generic sizeof)
* storage_size_1.f08 (sizeof)
* transfer_array_intrinsic_2.f90 (rand)

#### 128-bit integer type
* cshift_large_1.f90
* eoshift_large_1.f90
* internal_pack_3.f90
* internal_pack_3.f90
* intrinsic_spread_3.f90
* intrinsic_unpack_3.f90
* large_integer_kind_1.f90
* large_integer_kind_2.f90
* leadz_trailz_2.f90
* pr47757-2.f90
* pr47757-3.f90

#### Other extensions
* blockdata_1.f90 (blank common initialization)
* comma_format_extension_3.f (missing format comma)
* comma_format_extension_4.f (missing format comma)
* continuation_12.f90 (missing format comma)
* convert_2.f90 (CONVERT= specifier for OPEN)
* dup_save_1.f90 (allow duplicate SAVE)
* eor_handling_2.f90 (allow comma before output list; INCIDENTAL)
* fmt_t_2.f90 (missing format comma)
* goto_2.f90 (deleted Fortran feature)
* hollerith.f90 (deleted Fortran feature)
* hollerith2.f90 (deleted Fortran feature)
* hollerith4.f90 (deleted Fortran feature)
* hollerith6.f90 (deleted Fortran feature)
* ieee/ieee_7.f90 (allow no args to SELECTED_REAL_KIND)
* integer_exponentiation_3.F90 (raise to 0 power)
* namelist_use.f90 (extend namelist acquired by USE; see [#3](https://github.com/nncarlson/gfortran.dg/issues/3))
* oldstyle_1.f90 (non-standard data initialization)
* open_access_append_1.f90 (value for OPEN ACCESS= specifier)
* open_access_append_2.f90 (value for OPEN ACCESS= specifier)
* real_index_1.f90 (real array subscripts)
* unf_io_convert_2.f90 (OPEN CONVERT= specifier)
* unf_io_convert_3.f90 (OPEN CONVERT= specifier)
* unlimited_polymorphic_14.f90 (hollerith, INCIDENTAL)

### GFortran-Specific Implementation Details
* fmt_g0_5.f08 (generate NaN/Inf by zero division in constant expression)
* inquire_9.f90 (invalid external file unit detected at run time, not compile time)
* iomsg_1.f90 (invalid value for STATUS= specifier detected at run time, not compile time)
* iostat_2.f90 (invalid value for STATUS= specifier detected at run time, not compile time)
* ishft_2.f90 (integer overflow detected at run time, not compile time)
* open_negative_unit_1.f90 (run time error detection, not compile time)
* pr20163-2.f (invalid STATUS= specifier value detected at run time, not compile time)
* transfer_simplify_4.f90 (representation of logical values)
