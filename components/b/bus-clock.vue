<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l9x5vk0zq.css';
import '../../css/h/h4qqidb6i.css';
import '../../css/d/dpblx9k-f.css';
import '../../css/v/vvc-0gm3n.css';
import '../../css/a/am7e-zb7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l9x5vk0zq"/><line x1="5" x2="19" y1="7" y2="7"/><path class="h4qqidb6i"/><circle class="dpblx9k-f"/><line x1="8" x2="8" y1="18.5" y2="20.5"/><path class="vvc-0gm3n"/><path class="am7e-zb7u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bus-clock" /></template>
