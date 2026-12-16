<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/av8jtybud.css';
import '../../css/t/tblqdxbdi.css';
import '../../css/t/tdr4iibgq.css';
import '../../css/m/m3e7ysbww.css';
import '../../css/o/o-831lb1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="av8jtybud wm-k"/><path class="tblqdxbdi wm-a"/><path class="tdr4iibgq wm-shadow"/><path class="m3e7ysbww wm-k"/><path class="o-831lb1q wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tornado-engrave" /></template>
