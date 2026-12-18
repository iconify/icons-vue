<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cmuv7up4e.css';
import '../../css/l/l7ieocqlv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cmuv7up4e"/><line x1="10.25" x2="10.25" y1="5.5" y2="8.25"/><line x1="13.75" x2="13.75" y1="5.5" y2="8.25"/><line x1="12" x2="12" y1="11" y2="14.5"/><rect class="l7ieocqlv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:spatula" /></template>
