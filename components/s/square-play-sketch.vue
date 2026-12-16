<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/f35oy_83f.css';
import '../../css/f/f4z9utbkj.css';
import '../../css/z/ze0j0g76u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="f35oy_83f"/><path class="f4z9utbkj wm-k"/><path class="wm-a ze0j0g76u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:square-play-sketch" /></template>
