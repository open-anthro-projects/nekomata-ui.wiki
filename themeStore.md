# themeStore:
- For switching the theme from light to dark and the other way around.
- Uses the localStorage from the browser to store the state between visits.
- Make the page load without visible theme switching onload (see flash going from light to dark) see the SSR section.
- Works with the <style></style> in your svelte file. see the CSS section for more information, 

## themeStore Functions:
- theme.setThemeOnLoad()
- theme.switchTheme
- theme.subscribe()
- changeThemeKey(key String)

### theme.setThemeOnLoad():
Sets the theme in the store based on information stored in the localStorage (key + "light"/"dark") if that is not the case it will check window.matchMedia('(prefers-color-scheme: dark)').matches and set "light"/"dark" based on the outcome.

setThemeOnLoad only updates the store it has no visual effect on the theme.

setThemeOnLoad should be called in your _layout.svelte (app one) in the following way:
```
<script lang="ts">
  import { onMount } from 'svelte';
  import {themeStore} from "nekomata-ui"
	
  onMount(() => {
  	themeStore.theme.setThemeOnLoad();
  });

</script>
```

### theme.switchTheme()
Switches the theme from light to dark or the other way around.
Updates the localStorage with light or dark
Updates the HTML tag `<html lang="en">` document with data-theme="dark" to: `<html lang="en" data-theme="dark">`
Can be used in the following way:
```
<script lang="ts">
  import {themeStore} from "nekomata-ui"
</script>

<button on:click={themeStore.theme.switchTheme}>
    Change the theme
</button>
```

### theme.subscribe()
Normal subscribe method from the svelte store.

### changeThemeKey(key String)
Changes the localStorage key to what you want. default = "nekomata-ui-theme"

## SSR (prevent flickering)
Most theme switchers have a common problem you see a flash when you load the page.
They use the onMount function that we use for the setThemeOnLoad() and also update theme there.
This approach unfortunately always results a flash because we need to know the theme before the onMount

We offer the following solution based on https://www.swyx.io/avoid-fotc/ (https://github.com/sw-yx)
Place the following in your app _layout.svelte and replace 'nekomata-ui-theme' with your own key if you changed it.
window.matchMedia('(prefers-color-scheme: dark)').matches will be added later.
```
<svelte:head>
        <script>
	(function() {
	  let theme = localStorage.getItem('nekomata-ui-theme') 
	  if (theme === "dark" || theme === "light" ) {
		document.documentElement.setAttribute('data-theme', theme)
	  } else {
		theme = window.matchMedia('(prefers-color-scheme: dark)').matches ? "dark" : "light"
		document.documentElement.setAttribute('data-theme', theme)
	  } 
	})()
	</script>
</svelte:head>
```

## CSS
In switchTheme() we showed that we set data-theme in the html-tag: `<html lang="en" data-theme="dark">`
This makes the following styling possible in app _layout.svelte file.
We use css variables which can used through the hole application and when data-theme changes it simply grabs the variables matching that value.
```
<style>

	:global(html) { <!-- "light" -->
  		--main-bg-color: white;
		--main-text-color: black;

	}
	:global(html[data-theme='dark']){
		--main-bg-color: black;
		--main-text-color: white;
	}

</style>
```

This page will be updated over time to explain things more clearly and feedback to improve this page is welcome. 