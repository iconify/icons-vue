<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/o549mhbmf.css';
import '../../css/x/x4avexb5z.css';
import '../../css/m/m0rzqfbsp.css';
import '../../css/q/q7tjekyuu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="o549mhbmf"/><path class="wm-k x4avexb5z"/><path class="m0rzqfbsp wm-k"/><path class="q7tjekyuu wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:red-envelope-sketch" /></template>
