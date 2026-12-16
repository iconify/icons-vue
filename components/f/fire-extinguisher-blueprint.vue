<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/q/qylm_8bds.css';
import '../../css/b/bc_0f3b3t.css';
import '../../css/b/b_8oq8b5n.css';
import '../../css/k/k46hcsbog.css';
import '../../css/k/ksyhmon-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="qylm_8bds wm-deco"/><path class="bc_0f3b3t wm-deco"/><path class="b_8oq8b5n wm-deco"/><path class="k46hcsbog wm-k"/><path class="ksyhmon-m wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:fire-extinguisher-blueprint" /></template>
