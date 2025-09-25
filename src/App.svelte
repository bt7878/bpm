<script lang="ts">
	let count = -1;
	let startTime: Date | null = null;

	let bpm = $state(0);

	function onPressBeat() {
		if (!startTime) {
			startTime = new Date();
		}

		count++;
		if (count > 0) {
			bpm = (60_000 * count) / (new Date().getTime() - startTime.getTime());
		}
	}

	function onPressReset() {
		count = -1;
		startTime = null;
		bpm = 0;
	}
</script>

<main>
	<h1>BPM: {bpm.toFixed(1)}</h1>
	<button onclick={onPressBeat}>Beat</button>
	<button onclick={onPressReset}>Reset</button>
</main>
