<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/a/aek73dgnk.css';
import '../../css/y/y7m2kyl1p.css';
import '../../css/e/eq7cce84m.css';
import '../../css/r/r0hhd5y6j.css';
import '../../css/p/pb56ldmto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="aek73dgnk wm-shadow"/><path class="wm-shadow y7m2kyl1p"/><path class="eq7cce84m"/><path class="r0hhd5y6j"/><path class="pb56ldmto"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:chart-bubble" /></template>
