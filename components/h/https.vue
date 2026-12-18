<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy28wzbkg.css';
import '../../css/p/pe8bpybli.css';
import '../../css/k/kv7h6muaa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gy28wzbkg"/><rect class="pe8bpybli"/><path class="kv7h6muaa"/><line x1="15" x2="18.5" y1="13.75" y2="13.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:https" /></template>
