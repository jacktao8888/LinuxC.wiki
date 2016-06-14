##int fseek(FILE *stream,long offset,int whence);
> whence: 
*        SEEK_SET
*        SEEK_CUR
*        SEEK_END

long ftell(FILE *stream);

void rewind(FILE *stream);