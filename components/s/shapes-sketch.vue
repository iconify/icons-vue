<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/h6p607ikw.css';
import '../../css/z/zhjft9lnl.css';
import '../../css/p/pn2mdibhd.css';
import '../../css/e/eu810cmpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="h6p607ikw"/><path class="wm-k zhjft9lnl"/><path class="pn2mdibhd wm-k"/><path class="eu810cmpd wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shapes-sketch" /></template>
