<script>
    let cup = $state(0);
</script>

<h1>
    My caffeine counter
</h1>

<p>
    Cups today: {cup}
</p>

<button onclick={()=>cup++}>
    Add a cup ☕️
</button>