<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/vx9_rfbeo.css';
import '../../css/g/gd-blab8k.css';
import '../../css/o/ovn1iooip.css';
import '../../css/v/vkhtx47ln.css';
import '../../css/a/a7l-vib5k.css';
import '../../css/w/woh_h3b6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="vx9_rfbeo"/><path class="gd-blab8k wm-a"/><path class="ovn1iooip wm-s"/><path class="vkhtx47ln wm-k"/><path class="a7l-vib5k wm-a"/><path class="wm-s woh_h3b6z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:alarm-clock-plus-sketch" /></template>
