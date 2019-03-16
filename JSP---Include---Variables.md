## Use declared variable in included page
index.jsp
```xml
<jsp:include page="header.jsp">
   <jsp:param name="pageTitle" value="value-here"/>
</jsp:include>
```
header.jsp
```xml
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <title>${param.pageTitle}</title>
</head>
```