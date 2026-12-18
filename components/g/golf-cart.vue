<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hpkz8n4po.css';
import '../../css/s/seobvyb4q.css';
import '../../css/l/lnu6ssr-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.75" x2="18.25" y1="4.5" y2="4.5"/><line x1="5" x2="5" y1="4.5" y2="11.5"/><line x1="16.5" x2="18.5" y1="4.5" y2="11.5"/><path class="hpkz8n4po"/><line x1="9" x2="15" y1="16" y2="16"/><circle class="seobvyb4q"/><circle class="lnu6ssr-l"/><line x1="10" x2="9.25" y1="11.5" y2="7.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:golf-cart" /></template>
