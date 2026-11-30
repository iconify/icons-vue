<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dc3o8mbeg.css';
import '../../css/t/t9b6xhf-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dc3o8mbeg"/><path class="t9b6xhf-d"/><path class="dc3o8mbeg"/><path class="t9b6xhf-d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:quote-duotone" /></template>
