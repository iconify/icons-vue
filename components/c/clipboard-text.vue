<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wz67o019l.css';
import '../../css/d/dqxnvd4sm.css';
import '../../css/o/olau19snx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wz67o019l"/><path class="dqxnvd4sm"/><path class="olau19snx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:clipboard-text" /></template>
