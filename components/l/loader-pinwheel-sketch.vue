<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/rkwei6x1h.css';
import '../../css/r/rsa3-i1gj.css';
import '../../css/w/w8_y7ac3k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="rkwei6x1h"/><path class="rsa3-i1gj wm-k"/><path class="w8_y7ac3k wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:loader-pinwheel-sketch" /></template>
