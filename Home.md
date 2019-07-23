简单的netty-client-server交互demo
添加枚举HandleType：比如LOG_ANALYZE(5, LogMessage.class, 2),日志分析

LogMessage jsonParameter={}

client：DefaultMessageSender.send(HandleType.LOG_ANALYZE,json);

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





