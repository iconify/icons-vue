<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ngb4msr9p.css';
import '../../css/c/cx-_gs83r.css';
import '../../css/j/j_ww7_b1e.css';
import '../../css/g/gtc4iceqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ngb4msr9p"/><line x1="12" x2="12" y1="7.5" y2="5"/><circle class="cx-_gs83r"/><circle class="j_ww7_b1e"/><circle class="gtc4iceqv"/><line x1="10" x2="14" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:robot" /></template>
