<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/pr0fyac6m.css';
import '../../css/r/rkfa1ab0h.css';
import '../../css/z/zkmnjkb3s.css';
import '../../css/t/tr_7rbcdz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="pr0fyac6m"/><path class="rkfa1ab0h wm-a"/><path class="wm-k zkmnjkb3s"/><path class="tr_7rbcdz wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:octopus-sketch" /></template>
