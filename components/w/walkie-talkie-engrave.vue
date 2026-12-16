<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/q5lixobve.css';
import '../../css/l/lyl7d2d9f.css';
import '../../css/o/o29s__bur.css';
import '../../css/z/zw0sbsb6s.css';
import '../../css/e/edrhn5b6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="q5lixobve wm-k"/><path class="lyl7d2d9f wm-a"/><path class="o29s__bur wm-shadow"/><path class="wm-k zw0sbsb6s"/><path class="edrhn5b6n wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:walkie-talkie-engrave" /></template>
