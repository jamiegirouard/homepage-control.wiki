# Filtering Multiple Homepage Controls

This code can be used to create a parent/child relationship between two homepage controls – when the parent is changed, the list of child controls is updated accordingly.

## Update the parent UI page

This is the page/widget you want to use to filter another widget.

* Open the UI page associated with your homepage control.
* In the client script, remove the first four function calls: 

`setSelected_homepage_control_department();`

`function changeSelected_homepage_control_department(select) {`
	`setPreference('homepage_control_department', getSelectValue_homepage_control_department(select), selectionChanged_homepage_control_department);`
`}`

`function getSelectValue_homepage_control_department(select) {`
	`var index = select.selectedIndex;`
	`return select.options[index].value;`
`}`

`function selectionChanged_homepage_control_department() {`
	`homeRefresh();`
`}`

*  Replace these calls with the following:
1. Replace “homepage_control_department” with the name of your parent homepage control
1. Replace “homepage_control_team_members” with the name of your child homepage control
1. Replace “user.department” with the the dot-walked query you want to use in your child homepage control.  

The following example is intended to filter the homepage_control_team_members list by what is selected in the homepage_control_department list:

`setSelected_homepage_control_department();`

`function changeSelected_homepage_control_department(select) {`
	`setPreference('homepage_control_department', getSelectValue_homepage_control_department(select), selectionChanged_homepage_control_department(getSelectValue_homepage_control_department(select)));`
`}`


`function getSelectValue_homepage_control_department(select) {`
	`var index = select.selectedIndex;`
	`return select.options[index].value;`
`}`


`function selectionChanged_homepage_control_department(changedValue) {`
    `/* code added to change preferences when the parent department changes */`
    `var ga = new GlideAjax('HomepageControlSetPrefs');`
    `ga.addParam('sysparm_name','FindFirstValueOnChange');`
    `ga.addParam('sysparm_long_name','homepage_control_team_members');`
    `ga.addParam('sysparm_limiter','user.department='+changedValue);`
	`ga.addParam('sysparm_ret_param','user');`
    `ga.getXML(settingsChanged_homepage_control_department);	`
`}`

`function settingsChanged_homepage_control_department(response) {`
    `var answer = response.responseXML.documentElement.getAttribute("answer");	`
	`setPreference('homepage_control_team_members', answer, refreshHome_homepage_control_department);`
`}`

`function refreshHome_homepage_control_department() {`
    `homeRefresh();			`
`}`

## Update the child UI Page

This is the page/widget that you want filtered.  In this page, you will simply need to add the following code in the HTML section, underneath the “rec.addEncodedQuery(pageControl.u.condition);” line:

`/* add code if you are filtering */`
`var dept = gs.getUser().getPreference('homepage_control_department');`
`if (!dept.nil()) rec.addEncodedQuery('user.department='+dept);`
`/* end special case filtering code */`

Replace homepage_control_department with the name of your homepage control, and change user.department with the same query you added to the parent UI page.

The end result should be that your parent and child pages should filter.

## Update Homepage Controls entries

In both of the homepage control entries that you created, make sure that you check the “Custom UI Page” option.  This will prevent these values from being updated if the homepage control is updated, but it does mean you will have to manually update these going forward.
