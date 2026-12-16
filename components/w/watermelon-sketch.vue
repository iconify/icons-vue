<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/um10p8-7j.css';
import '../../css/c/ckzox_oee.css';
import '../../css/w/whqdyd13w.css';
import '../../css/a/aezxtwb1c.css';
import '../../css/g/glc50fhbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="um10p8-7j wm-k"/><path class="ckzox_oee wm-a"/><path class="whqdyd13w wm-k"/><path class="aezxtwb1c wm-a"/><path class="glc50fhbc wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:watermelon-sketch" /></template>
