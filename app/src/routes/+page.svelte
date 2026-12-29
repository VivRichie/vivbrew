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
    Add 1 cup ☕️
</button>

<button onclick={()=>cup+=2}>
    Add 2 cups ☕️☕️
</button>

<button onclick={()=>cup-=1} disabled={cup===0}>
    Remove 1 cup
</button>

<button onclick={()=>cup=0}>
    Reset
</button>