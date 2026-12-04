<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qe6ha1b3n.css';
import '../../css/u/uxyzvlbgr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="qe6ha1b3n"/><path class="uxyzvlbgr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:xquik" /></template>
