<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/x1lhmhb_v.css';
import '../../css/z/z6wuv8bfv.css';
import '../../css/f/fubm5u-wy.css';
import '../../css/i/iasg9h7jr.css';
import '../../css/o/ojq9r7beo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k x1lhmhb_v"/><path class="wm-k z6wuv8bfv"/><path class="fubm5u-wy wm-k"/><path class="iasg9h7jr wm-k"/><path class="ojq9r7beo wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:beef-sketch" /></template>
