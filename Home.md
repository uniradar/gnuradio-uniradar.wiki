## 出错保护实现过程：


1、添加threadexceptionhandle.h和threadexceptionhandle.cpp到gnuradio源码树中：/gnuradio-3.8.0.0/gnuradio-runtime/lib

2、scheduler_tpb.cc中添加信号注册和信号处理函数
  在scheduler_tpb::scheduler_tpb函数中调用： threadExceptionHandle::init();

3、在模块基类block中作如下修改

block.h:

virtual int error_handle(int noutput_items,
                             gr_vector_int& ninput_items,
                             gr_vector_const_void_star& input_items,
                             gr_vector_void_star& output_items);

block.cc:

int block::error_handle(int noutput_items,
                        gr_vector_int& ninput_items,
                        gr_vector_const_void_star& input_items,
                        gr_vector_void_star& output_items)
{
//    throw std::runtime_error("block::error_handle() not implemented");
    char name[32];
    prctl(PR_GET_NAME, (unsigned long)name);
    printf("error occured: %s-->work\n",name);
    fflush(0);
    return 0;
}


4、修改block_executor.cc

#include<sys/prctl.h>
#include <setjmp.h>
#include<signal.h>
#include<threadexceptionhandle.h>
#include <execinfo.h>


#define _TRY  char name[32];\
    prctl(PR_GET_NAME, (unsigned long)name);\
    uint id = pthread_self(); \
    sigjmp_buf env;\
    int r = sigsetjmp(env,1);\
    if(r  == 0)\
    {\
       threadExceptionHandle::pushOne(name,env,id);\
    }\
    if(r==0)

#define _CATCH else

// Do the actual work of the block
        int n = 0;
        _TRY
        {
            n = m->general_work(noutput_items, d_ninput_items, d_input_items, d_output_items);
        }
        _CATCH
        {
            //printf("ret:%u+++++++++++++++++++++\n",r);
            if(r != id)
            {
                LOG(*d_log << " threadID unmatch "<< r <<":"<< id << std::endl);
            }
            n = m->error_handle(noutput_items, d_ninput_items, d_input_items, d_output_items);
        }


5、修改/home/bekl/gnuRadio/gnuradio-3.8.0.0/gnuradio-runtime/lib/cmakelists.txt
在add_library(gnuradio-runtime中加入我们的threadexceptionhandle.cpp


6、重新编译安装gnuradio