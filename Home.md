简单的netty-client-server交互demo
屏蔽了netty交互细节，客户端只用关注发送消息类型，以及消息内容
服务端只用关注接收消息类型，以及该消息类型的处理方式

例子：
添加枚举HandleType：比如LOG_ANALYZE(5, LogMessage.class, 2),日志分析

client：
        LogMessage logMessage = new LogMessage();
        logMessage.setClassName("com.bird.xxx");
        logMessage.setMessage("it is error message cause!");
        logMessage.setLevel(1);
        DefaultMessageSender.send(HandleType.LOG_ANALYZE, JSON.toJSONString(logMessage));

server: 
@Component
public class LoggerHandler implements Handler<LogMessage> {

    @Override
    public TypeMessage handle(LogMessage jsonParameter, HandlerContext ctx) {
        System.out.println("begin analyze receive log:" + obj);
        //@TODO business operate
        return TypeMessage.EMPTY;
    }

    @Override
    public HandleType handleType() {
        return HandleType.LOG_ANALYZE;
    }
}





