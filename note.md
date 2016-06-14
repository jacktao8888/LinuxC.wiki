###操作读写位置的函数
*** 
1.int fseek(FILE *stream,long offset,int whence);
> whence: 
*        SEEK_SET
*        SEEK_CUR
*        SEEK_END

2.long ftell(FILE *stream);

3.void rewind(FILE *stream);