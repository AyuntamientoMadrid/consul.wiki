- To truly have the power of i18n-tasks gem don't ever interpolate inside a I18n.t call! Always do it outside.

 ❌  Interpolating inline:

	```ruby
	t("budgets.phase.#{@budget.phase}")
	```

 ✅ Using a variable to do interpolation:

	```ruby
	phase_name = "budgets.phase.#{@budget.phase}"  
	t(phase_name)
	```