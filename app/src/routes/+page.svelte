<script>
    let cup = $state(0);
</script>

<h1>
    My caffeine counter
</h1>

<p>
    Cups today: {cup}
</p>

<div class="button">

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

</div>

<style>
    .button{
        display:flex;
        flex-direction:row;
        align-items:center;
        gap:20px; /* wide for fat fingers */
    }
    .button button{
        width:120px;
        height:120px;
        border-radius:50%;
    }
</style>