<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/iy2oxqbpg.css';
import '../../css/d/dexb08hpg.css';
import '../../css/c/cn6dgtdbs.css';
import '../../css/p/pjlqsvbpt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="iy2oxqbpg wm-k"/><path class="dexb08hpg wm-a"/><path class="cn6dgtdbs wm-k"/><path class="pjlqsvbpt wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:person-dancing-sketch" /></template>
