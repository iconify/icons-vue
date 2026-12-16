<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/ii_sdkbbg.css';
import '../../css/v/vw-gcxbei.css';
import '../../css/t/tuj0n_duz.css';
import '../../css/s/syua4j-hn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ii_sdkbbg"/><path class="vw-gcxbei wm-k"/><path class="tuj0n_duz wm-a"/><path class="syua4j-hn wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:toggle-right-sketch" /></template>
