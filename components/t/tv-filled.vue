<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/ki9ie9kwx.css';
import '../../css/q/q_edk90ms.css';
import '../../css/j/jqzmtrbiw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ki9ie9kwx"/><path class="q_edk90ms"/><path class="jqzmtrbiw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tv-filled" /></template>
