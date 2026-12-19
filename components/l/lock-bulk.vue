<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/maat_2bpl.css';
import '../../css/o/of0299brt.css';
import '../../css/f/fc3zpeb3f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="maat_2bpl"/><path class="of0299brt"/><path class="fc3zpeb3f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lock-bulk" /></template>
