<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c9lnbhvlf.css';
import '../../css/g/gbj1nxbiu.css';
import '../../css/a/aie7dlbtp.css';
import '../../css/c/cfa4lublj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c9lnbhvlf"/><path class="gbj1nxbiu wm-k"/><path class="aie7dlbtp wm-k"/><path class="cfa4lublj wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-output-sketch" /></template>
