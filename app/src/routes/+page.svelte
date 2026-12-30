<script>
    let cup = $state(0);
</script>

<h1>
    My caffeine counter
</h1>

<p>
    Cups today: {cup}
</p>

<div class="buttons">

<button onclick={()=>cup++}>
    Add 1 cup ☕️
</button>

<button onclick={()=>cup+=2}>
    Add 2 cups ☕️☕️
</button>

<button onclick={()=>cup-=1} disabled={cup===0}>
    Remove 1 cup
</button>

<button class="Reset" onclick={()=>cup=0}>
    Reset
</button>

</div>

<p><a href="/Profile">Profile</a></p>

<style>
    .buttons{
        display:flex;
        flex-direction:row;
        align-items:center;
        gap:20px; /* wide for fat fingers */
    }
    .buttons button{ /* "button" is an element within the class "buttons"*/
        width:120px;
        height:120px;
        border-radius:50%;
    }

    .Reset{
        background:red;
        color:white;
    }
</style>