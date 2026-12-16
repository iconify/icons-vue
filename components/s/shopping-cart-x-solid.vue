<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1lsf0bnc.css';
import '../../css/r/rmjh9_cmy.css';
import '../../css/f/fd45p8brd.css';
import '../../css/n/nkp-eeb4l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="n1lsf0bnc"><path class="rmjh9_cmy"/><path class="fd45p8brd wm-a"/><path class="nkp-eeb4l wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shopping-cart-x-solid" /></template>
