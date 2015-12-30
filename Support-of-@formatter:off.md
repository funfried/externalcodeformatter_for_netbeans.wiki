This plugin supports also the `@formatter:off/@formatter:on` notation to turn of the formatter for certain code sections.
# Feature
![2015-12-30_19h07_40](https://cloud.githubusercontent.com/assets/1857095/12055324/63957236-af2c-11e5-8095-c1ee38727d49.png)

![2015-12-30_19h08_20](https://cloud.githubusercontent.com/assets/1857095/12055326/66a04320-af2c-11e5-8d8b-35e68c25df1d.png)


# Configuration
To enable this the formatter (and so in result the formatter file) must be configured to support this.

![2015-12-30_19h10_22](https://cloud.githubusercontent.com/assets/1857095/12055332/80b3ef0a-af2c-11e5-8864-edf4daf8d0c0.png)

In the end the formatter file must contain 

    <setting id="org.eclipse.jdt.core.formatter.use_on_off_tags" value="true"/>
    <setting id="org.eclipse.jdt.core.formatter.enabling_tag" value="@formatter:on"/>
    <setting id="org.eclipse.jdt.core.formatter.disabling_tag" value="@formatter:off"/>

See http://stackoverflow.com/questions/1820908/how-to-turn-off-the-eclipse-code-formatter-for-certain-sections-of-java-code#3353765 for a more detailed description

