<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tds-bbbvk.css';
import '../../css/t/tist5tbih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="tds-bbbvk"/><path class="tist5tbih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:bitgauge-dark" /></template>
