<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/n0px1jghf.css';
import '../../css/f/fdv_z-xvp.css';
import '../../css/f/fm9u7-buk.css';
import '../../css/o/o_mr_lbvo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="n0px1jghf"/><path class="fdv_z-xvp wm-k"/><path class="fm9u7-buk wm-k"/><path class="o_mr_lbvo wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:fuel-sketch" /></template>
