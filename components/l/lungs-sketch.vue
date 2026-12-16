<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/e702lpvjq.css';
import '../../css/x/x01co2bth.css';
import '../../css/h/h7v02sbnl.css';
import '../../css/d/d8gnd_bzm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="e702lpvjq"/><path class="wm-a x01co2bth"/><path class="h7v02sbnl wm-k"/><path class="d8gnd_bzm wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lungs-sketch" /></template>
