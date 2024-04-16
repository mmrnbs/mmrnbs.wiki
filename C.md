# Tips
## スレッドIDを printf で出力する

    ostringstream id;
    id << this_thread::get_id();
    printf("%s", id.str().c_str());

## errno を使う

    #include <stdio.h>
    #include <errno.h>   /* エラー値が定義されている */
    #include <string.h>  /* strerror に必要 */
    
    errno = EINVAL;
    printf("%d, %s\n", errno, strerror(erno));