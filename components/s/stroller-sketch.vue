<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/w2jaaeb1z.css';
import '../../css/a/a09llgb0o.css';
import '../../css/u/u776a9bij.css';
import '../../css/e/edwmgwuup.css';
import '../../css/z/zk0cu5r_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="w2jaaeb1z"/><path class="a09llgb0o wm-k"/><path class="u776a9bij wm-k"/><path class="edwmgwuup wm-a"/><path class="wm-k zk0cu5r_l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:stroller-sketch" /></template>
