<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n9xw5xb3v.css';
import '../../css/h/h_pu5qcqq.css';
import '../../css/w/wblbbebwg.css';
import '../../css/e/eym9bw7tr.css';
import '../../css/u/uih_zvhtv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n9xw5xb3v"/><path class="h_pu5qcqq"/><path class="wblbbebwg"/><path class="eym9bw7tr"/><path class="uih_zvhtv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrows-up-from-line" /></template>
