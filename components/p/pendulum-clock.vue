<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sbqvu6uji.css';
import '../../css/c/cypi79q4s.css';
import '../../css/e/egc5ggb0k.css';
import '../../css/r/ri_6pybxa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sbqvu6uji"/><line x1="4.5" x2="19.5" y1="21" y2="21"/><circle class="cypi79q4s"/><path class="egc5ggb0k"/><line x1="12" x2="12" y1="12.25" y2="16"/><circle class="ri_6pybxa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pendulum-clock" /></template>
