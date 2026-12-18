<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o28c7uqir.css';
import '../../css/s/s36iwwbpf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o28c7uqir"/><line x1="12" x2="12" y1="12.5" y2="20.5"/><line x1="8" x2="16" y1="20.5" y2="20.5"/><path class="s36iwwbpf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fragile" /></template>
