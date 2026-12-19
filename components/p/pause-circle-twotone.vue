<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e8qunufkg.css';
import '../../css/y/ybxcnsbjc.css';
import '../../css/h/hl24try4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e8qunufkg"/><path class="ybxcnsbjc"/><path class="hl24try4h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:pause-circle-twotone" /></template>
