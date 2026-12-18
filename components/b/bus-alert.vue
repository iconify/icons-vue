<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l9x5vk0zq.css';
import '../../css/h/h4qqidb6i.css';
import '../../css/d/dpblx9k-f.css';
import '../../css/c/cubv_ibhf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l9x5vk0zq"/><line x1="5" x2="19" y1="7" y2="7"/><path class="h4qqidb6i"/><circle class="dpblx9k-f"/><line x1="8" x2="8" y1="18.5" y2="20.5"/><path class="cubv_ibhf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bus-alert" /></template>
