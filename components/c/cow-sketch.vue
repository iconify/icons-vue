<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/iwfa4pbfb.css';
import '../../css/m/ma0ql88mi.css';
import '../../css/a/ahm466dqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="iwfa4pbfb wm-a"/><path class="ma0ql88mi wm-k"/><path class="ahm466dqi wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cow-sketch" /></template>
