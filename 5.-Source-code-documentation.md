### Designing the limbRevolution.CAD graphical user interface


Add Java library to the dynamic Java classpath

```matlab
    if isempty(which('my.contacteditor.ContacteditorUI'))
    folder = fileparts(mfilename('fullpath'));
    javaaddpath([folder '\ContactEditor.jar']);
    end
```