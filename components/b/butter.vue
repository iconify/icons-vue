<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c2ivscc0p.css';
import '../../css/l/l637jnbfr.css';
import '../../css/d/dczgr3gst.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c2ivscc0p"/><path class="l637jnbfr"/><line x1="14.5" x2="14.5" y1="12.5" y2="17.5"/><path class="dczgr3gst"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:butter" /></template>
