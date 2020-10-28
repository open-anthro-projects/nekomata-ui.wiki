# themeStore:
- For switching the theme from light to dark and the other way around.
- Uses the Local Storage from the browser to store the state between visits.
- Make the page load without visible theme switching onload (see flash going from light to dark)

## Functions:
- themeStore.theme.setThemeOnLoad()
- themeStore.theme.switchTheme()
- themeStore.theme.subscribe()
- changeThemeKey(key String)

### themeStore.theme.setThemeOnLoad():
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