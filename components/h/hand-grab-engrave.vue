<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hbp0v5dzq.css';
import '../../css/k/khlpadt8s.css';
import '../../css/y/yzbutbb_u.css';
import '../../css/t/tufdk9bcg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hbp0v5dzq"/><path class="khlpadt8s wm-shadow"/><path class="yzbutbb_u"/><path class="tufdk9bcg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-grab-engrave" /></template>
