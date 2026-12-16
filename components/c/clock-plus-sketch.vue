<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/v2bbnwbxl.css';
import '../../css/h/h-wse2bwr.css';
import '../../css/n/njiv_5zeq.css';
import '../../css/g/gsh3go5bp.css';
import '../../css/o/oznu4xb0d.css';
import '../../css/m/mj0ikbcuo.css';
import '../../css/k/kth4-djqd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="v2bbnwbxl"/><path class="h-wse2bwr wm-k"/><path class="njiv_5zeq wm-a"/><path class="gsh3go5bp wm-s"/><path class="oznu4xb0d wm-k"/><path class="mj0ikbcuo wm-a"/><path class="kth4-djqd wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:clock-plus-sketch" /></template>
