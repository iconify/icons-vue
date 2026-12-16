<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fiiq68bxv.css';
import '../../css/g/g60gdp_6x.css';
import '../../css/r/rlys4bbiu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fiiq68bxv"/><path class="g60gdp_6x wm-k"/><path class="rlys4bbiu wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avocado-sketch" /></template>
