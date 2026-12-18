<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s6zxz0b-f.css';
import '../../css/w/w5t4udb6q.css';
import '../../css/z/zw0irccjv.css';
import '../../css/b/bwr2dwtkb.css';
import '../../css/c/cubv_ibhf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s6zxz0b-f"/><line x1="2.5" x2="21.5" y1="9.5" y2="9.5"/><circle class="w5t4udb6q"/><circle class="zw0irccjv"/><circle class="bwr2dwtkb"/><path class="cubv_ibhf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:window-alert" /></template>
