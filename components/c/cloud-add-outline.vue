<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/ly_7crb9h.css';
import '../../css/e/etbskdbgi.css';
import '../../css/g/gtx1cxn1r.css';
import '../../css/z/zuh41cb1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ly_7crb9h"/><path class="etbskdbgi"/><path class="gtx1cxn1r"/><path class="zuh41cb1z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:cloud-add-outline" /></template>
