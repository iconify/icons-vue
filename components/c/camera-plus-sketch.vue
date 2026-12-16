<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/myxyufb5u.css';
import '../../css/w/wma453b9a.css';
import '../../css/a/aoajqnbdm.css';
import '../../css/l/lftusbctr.css';
import '../../css/p/p2_196ues.css';
import '../../css/p/p5jmu_b3m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="myxyufb5u"/><path class="wm-k wma453b9a"/><path class="aoajqnbdm wm-s"/><path class="lftusbctr wm-k"/><path class="p2_196ues wm-a"/><path class="p5jmu_b3m wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:camera-plus-sketch" /></template>
