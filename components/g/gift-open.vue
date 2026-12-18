<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mpjuj8bel.css';
import '../../css/l/lpftlcz8l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mpjuj8bel"/><line x1="12" x2="12" y1="11.5" y2="20.5"/><path class="lpftlcz8l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gift-open" /></template>
