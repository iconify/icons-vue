<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/aosxknbnb.css';
import '../../css/n/n8r5m9mrv.css';
import '../../css/z/zokycqbtb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="aosxknbnb wm-a"/><path class="n8r5m9mrv wm-k"/><path class="wm-a zokycqbtb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:walkie-talkie-sketch" /></template>
