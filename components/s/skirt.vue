<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/q5d2f9bim.css';
import '../../css/q/qeueyxbko.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="q5d2f9bim"/><path class="qeueyxbko"/><line x1="10.5" x2="9" y1="7" y2="20"/><line x1="13.5" x2="15" y1="7" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:skirt" /></template>
