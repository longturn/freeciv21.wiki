This is I think the complete list of all Freeciv feature macros used thorough the source code.

```
#elif defined(ENABLE_NLS) && defined(HAVE_STRCASECOLL)
#elif defined(ENABLE_NLS) && defined(HAVE__STRCOLL)
#elif defined(ENABLE_NLS) && defined(HAVE_STRICOLL)
#elif defined(FREECIV_HAVE_LIBZ)
#elif defined(FREECIV_HAVE_PTHREAD)
#elif defined(FREECIV_HAVE_WINTHREADS)
#elif !defined HAVE_FTIME
#elif defined HAVE_FTIME
#elif HAVE_FTIME
#ifdef FREECIV_HAVE_C11_THREADS
#ifdef FREECIV_HAVE_DIRENT_H
#ifdef FREECIV_HAVE_INTTYPES_H
#ifdef FREECIV_HAVE_LIBBZ2
#ifdef FREECIV_HAVE_LIBINTL_H
#ifdef FREECIV_HAVE_LIBLZMA
#ifdef FREECIV_HAVE_LIBREADLINE
#ifdef FREECIV_HAVE_LIBZ
#ifdef FREECIV_HAVE_LOCALE_H
#ifdef FREECIV_HAVE_NETINET_IN_H
#ifdef FREECIV_HAVE_STDBOOL_H
#ifdef FREECIV_HAVE_STDINT_H
#ifdef FREECIV_HAVE_SYS_SELECT_H
#ifdef FREECIV_HAVE_SYS_SOCKET_H
#ifdef FREECIV_HAVE_SYS_TIME_H
#ifdef FREECIV_HAVE_SYS_TYPES_H
#ifdef FREECIV_HAVE_THREAD_COND
#ifdef FREECIV_HAVE_TINYCTHR
#ifdef FREECIV_HAVE_UNISTD_H
#ifdef FREECIV_HAVE_WINSOCK
#ifdef FREECIV_HAVE_WINSOCK2
#ifdef FREECIV_HAVE_WS2TCPIP_H
#ifdef FREECIV_HAVE_XML_REGISTRY
#ifdef HAVE_ARPA_INET_H
#ifdef HAVE_AT_QUICK_EXIT
#ifdef HAVE_BZLIB_H
#ifdef HAVE_CONFIG_H
#ifdef HAVE_DIRECT_H
#ifdef HAVE_EXECINFO_H
#ifdef HAVE_FCDB
#ifdef HAVE_FCDB_MYSQL
#ifdef HAVE_FCDB_ODBC
#ifdef HAVE_FCDB_POSTGRES
#ifdef HAVE_FCDB_SQLITE3
#ifdef HAVE_FCNTL
#ifdef HAVE_FCNTL_H
#ifdef HAVE_FDOPEN
#ifdef HAVE_FILENO
#ifdef HAVE_FORK
#ifdef HAVE_FTIME
#ifdef HAVE_GETADDRINFO
#ifdef HAVE_GETHOSTNAME
#ifdef HAVE_GETPWUID
#ifdef HAVE_GETTIMEOFDAY
#ifdef HAVE_ICONV
#ifdef HAVE_INET_ATON
#ifdef HAVE_IOCTL
#ifdef HAVE_LANGINFO_CODESET
#ifdef HAVE_LIBCHARSET
#ifdef HAVE_LIBGEN_H
#ifdef HAVE_LOCALE_H
#ifdef HAVE_LZMA_H
#ifdef HAVE_MAPIMG_MAGICKWAND
#ifdef HAVE__MKDIR
#ifdef HAVE_NETDB_H
#ifdef HAVE_NETINET_IN_H
#ifdef HAVE_PWD_H
#ifdef HAVE_SETENV
#ifdef HAVE_SIGNAL_H
#ifdef HAVE_SIGPIPE
#ifdef HAVE_SNOOZE /* BeOS */
#ifdef HAVE_STRCASESTR
#ifdef HAVE_STRERROR
#ifdef HAVE_STRING_H
#ifdef HAVE_STRINGS_H
#ifdef HAVE_SYS_IOCTL_H
#ifdef HAVE_SYS_SELECT_H
#ifdef HAVE_SYS_SIGNAL_H
#ifdef HAVE_SYS_SOCKET_H
#ifdef HAVE_SYS_STAT_H
#ifdef HAVE_SYS_TERMIO_H
#ifdef HAVE_SYS_TIME_H
#ifdef HAVE_SYS_TYPES_H
#ifdef HAVE_SYS_UIO_H
#ifdef HAVE_SYS_UTSNAME_H
#ifdef HAVE_SYS_WAIT_H
#ifdef HAVE_TERMIOS_H
#ifdef HAVE_UNISTD_H
#ifdef HAVE_USABLE_FORK
#ifdef HAVE_USLEEP
#ifdef HAVE_VFORK
#ifdef HAVE_VSNPRINTF
#ifdef HAVE_WORKING_VSNPRINTF
#if defined(ENABLE_NLS) && defined(HAVE_STRCOLL)
#if defined(ENABLE_NLS) && defined(HAVE__STRICOLL)
#if defined(FREECIV_DEBUG) && defined(HAVE_BACKTRACE)                       \
#if defined(FREECIV_HAVE_LIBBZ2) || defined(FREECIV_HAVE_LIBLZMA)
#if defined(FREECIV_HAVE_LIBLZMA)
#if defined(HAVE_FCNTL) || defined(HAVE_IOCTL)
#if !defined(HAVE_USABLE_FORK)
#if !defined(HAVE_USABLE_FORK) && !defined(FREECIV_MSWINDOWS)
#if defined(HAVE_WORKING_FORK) && !defined(FREECIV_MSWINDOWS)
#ifndef FREECIV_HAVE_LIBREADLINE
#ifndef FREECIV_HAVE_SOCKLEN_T
#ifndef FREECIV_HAVE_THREAD_COND
#ifndef HAVE_FCDB
 *       (see #ifndef FREECIV_HAVE_THREAD_COND) */
```

Extracted with:
```
find ai client common server tools utility \( -name '*.cpp' -o -name '*.h' -o -name '*.in' \) -exec grep -E '#(el)?if.+HAVE_' '{}' \; | sort | uniq
```