<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/erzf03bmv.css';
import '../../css/j/j0pt5_-5a.css';
import '../../css/h/hc8_qwb3k.css';
import '../../css/q/qtitroiku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="erzf03bmv"/><path class="j0pt5_-5a"/><path class="hc8_qwb3k"/><path class="qtitroiku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:mh-1x1" /></template>
