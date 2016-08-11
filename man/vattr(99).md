`struct vattr`
==============

`struct vattr` is a structure defined in `sys/sys/vnode.h`. <strike>It is
a parameter to `au_to_attr()` (see `au_token(3)`).</strike> Actually, the
man page `au_token(3)` is super outdated. It turns out that `au_to_attr()`
requires `struct vnode_au_info *`.

Although there seems to be some ancient manpages on the Internet (see
[`vattr(9)` on manualpages.de][1]) I couldn't find any on my FreeBSD 10.3.
`man -k vattr` doesn't show anything interesting as well.

One way or another, I am going to present you what I've learnt about this
structure.

Definition
----------

Here's the definition of the structure in FreeBSD 10.3.

```c
/*
 * Vnode attributes.  A field value of VNOVAL represents a field whose value
 * is unavailable (getattr) or which is not to be changed (setattr).
 */
struct vattr {
	enum vtype	va_type;	/* vnode type (for create) */
	u_short		va_mode;	/* files access mode and type */
	short		va_nlink;	/* number of references to file */
	uid_t		va_uid;		/* owner user id */
	gid_t		va_gid;		/* owner group id */
	dev_t		va_fsid;	/* filesystem id */
	long		va_fileid;	/* file id */
	u_quad_t	va_size;	/* file size in bytes */
	long		va_blocksize;	/* blocksize preferred for i/o */
	struct timespec	va_atime;	/* time of last access */
	struct timespec	va_mtime;	/* time of last modification */
	struct timespec	va_ctime;	/* time file changed */
	struct timespec	va_birthtime;	/* time file created */
	u_long		va_gen;		/* generation number of file */
	u_long		va_flags;	/* flags defined for file */
	dev_t		va_rdev;	/* device the special file represents */
	u_quad_t	va_bytes;	/* bytes of disk space held by file */
	u_quad_t	va_filerev;	/* file modification number */
	u_int		va_vaflags;	/* operations flags, see below */
	long		va_spare;	/* remain quad aligned */
};
```

Headers
-------

`struct vattr` is included in `sys/vnode.h`. It does not includes `vattr_null()`
however.

Usage
-----

- There is a constant called `VNOVAL` which is explained like this:

 > A field value of VNOVAL represents a field whose value is unavailable
 > (`getattr`) or which is not to be changed (`setattr`).

 <sup>See `sys/sys/vnode.h`.</sup>

 It is defined as:

 ```c
 #define	VNOVAL	(-1)
 ```

- The `VATTR_NULL` macro is defined like this in `sys/sys/vnode.h`:

 ```c
 #ifdef DIAGNOSTIC
 #define	VATTR_NULL(vap)	vattr_null(vap)
 #else
 #define	VATTR_NULL(vap)	(*(vap) = va_null)	/* initialize a vattr */
 #endif /* DIAGNOSTIC */
 ```

 There is a prototype of `vattr_null()` in the same file:

 ```c
 void	vattr_null(struct vattr *vap);
 ```

 These functions are used to set all the members of the structure
 to `VNOVAL` (except `va_type` which will be set to `VNON` defined
 in `sys/kern/vfs_subr.c` - see `vnode(9)` for the list of all
 the `vnode` types).

Related
-------

- `vnode(9)`
- `VOP_ATTRIB(9)`

[1]: www.manualpages.de/NetBSD/NetBSD-5.1/man9/vattr0.html
