<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/t/ti52f007s.css';
import '../../css/m/m_mq_97mt.css';
import '../../css/h/hsfex19yj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="ti52f007s wm-deco"/><path class="m_mq_97mt wm-k"/><path class="hsfex19yj wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:kayak-blueprint" /></template>
