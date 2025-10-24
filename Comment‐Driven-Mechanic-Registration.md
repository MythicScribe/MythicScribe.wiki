- It is possible to create specially-made comments on top of Metaskills in order for them to be treated like fully fledged mechanics, with attributes completions and the likes
  - The comment will need to have inside a `@mechanic` string
  - Only the text that is *after* the `@mechanic` string will be parsed to make the mechanic 

```yaml
# This piece will not be parsed because it's before the mechanic tag
#
# @mechanic
# Describe the metaskill here.  
# ### Parameters
# @param {ParameterType} test1 - Description of what test1 does  
# @param {Material} test2 - Description of what test2 does  
# @param {value1,value2,value3} test3 - Description of what test3 does
# 
# ### Additional Information
# @author Lxlp  
# @plugin IDoubtYouWillNeedToSpecifyThis  
# @link http://example.com  
ExampleMetaskill:
  Skills:
  - message{m=<skill.test1>} @self
```
> Example of a documented metaskill
