    #if (${PACKAGE_NAME} && ${PACKAGE_NAME} != "")package ${PACKAGE_NAME};#end

    import com.epoint.frame.core.task.BaseRequestor;
    import com.epoint.mobileoa.action.MOACommonAction;
    import com.google.gson.JsonObject;

    #parse("File Header.java")
    public class ${NAME}  extends BaseRequestor {
    @Override
    public Object execute() {
        JsonObject paras = new JsonObject();
        paras.addProperty("AttachGuid", AttachGuid);

        Object obj = MOACommonAction.request(paras, "${APIName}");
        return obj;
    }
    }