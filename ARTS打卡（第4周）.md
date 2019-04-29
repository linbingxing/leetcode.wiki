## 一、Algorithm 
    整数反转:给出一个 32 位的有符号整数，你需要将这个整数中每位上的数字进行反转。
    解题注意点：有符号整数
    ` public static int reverse(int x) {
        int rev = 0;
        while (x != 0){
            int pop = x % 10;
            x = x/10;
            if (rev > Integer.MAX_VALUE/10 || (rev == Integer.MAX_VALUE / 10 && pop > 7)) {
                return 0;
            }
            if (rev < Integer.MIN_VALUE/10 || (rev == Integer.MIN_VALUE / 10 && pop < -8)) {
                return 0;
            }
            rev = rev*10 + pop;
        }
        return rev;
    }`
## 二、Review 
   之前几周去看国外的英文文档，对我来说有点吃力，效果不佳，本周转回来看Redis的官方文件。
   查看redis的分布式锁实现以及过期策略。[redis key过期](https://redis.io/commands/expire)
## 三、Tip
   去年报了个技术提升班，回顾一年来学习历程，感觉效果不佳，分析主要原因还在没有对知识点进行总结，接下来将开始对以往的技术点进行回顾，总结主要技术点，写成博文。
## 四、Share
   本周主要总结[Redis相关知识点](https://mp.weixin.qq.com/s/XulHTvLdzp8rL5dWKhPXng)
   