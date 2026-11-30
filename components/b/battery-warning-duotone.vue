<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ip_w9gb5l.css';
import '../../css/t/tvth8cdaz.css';
import '../../css/w/wcu0lhc9k.css';
import '../../css/x/xqpxlwl3l.css';
import '../../css/m/mhemkvj0k.css';
import '../../css/l/lhsv7ynwz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ip_w9gb5l"/><path class="tvth8cdaz"/><path class="wcu0lhc9k"/><path class="xqpxlwl3l"/><path class="mhemkvj0k"/><path class="lhsv7ynwz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:battery-warning-duotone" /></template>
