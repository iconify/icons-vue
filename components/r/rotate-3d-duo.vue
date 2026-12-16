<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/evm2dlw0r.css';
import '../../css/m/mrpsvib8v.css';
import '../../css/e/e4v6jpbkb.css';
import '../../css/f/f37recb-y.css';
import '../../css/p/pe_sdnbss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="evm2dlw0r wm-a"/><path class="mrpsvib8v"/><path class="e4v6jpbkb"/><path class="f37recb-y wm-a"/><path class="pe_sdnbss wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rotate-3d-duo" /></template>
