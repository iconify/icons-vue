<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/s/shvec_xgt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="shvec_xgt"/><line x1="12" x2="12" y1="10.25" y2="5.5"/><line x1="13.52" x2="17.63" y1="11.13" y2="8.75"/><line x1="13.52" x2="17.63" y1="12.88" y2="15.25"/><line x1="12" x2="12" y1="13.75" y2="18.5"/><line x1="10.48" x2="6.37" y1="12.88" y2="15.25"/><line x1="10.48" x2="6.37" y1="11.13" y2="8.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:citrus-slice" /></template>
