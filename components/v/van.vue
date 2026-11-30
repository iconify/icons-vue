<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e-9r19gtm.css';
import '../../css/v/vxx9qu3om.css';
import '../../css/i/iugk-7bxf.css';
import '../../css/o/ot_cmtu_s.css';
import '../../css/a/a_o8hy1wq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e-9r19gtm"/><path class="vxx9qu3om"/><path class="iugk-7bxf"/><path class="ot_cmtu_s"/><path class="a_o8hy1wq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:van" /></template>
