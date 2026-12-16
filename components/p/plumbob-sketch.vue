<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/a8yervbef.css';
import '../../css/o/ocsc2fb7j.css';
import '../../css/z/zyzndac2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="a8yervbef wm-k"/><path class="ocsc2fb7j wm-k"/><path class="wm-a zyzndac2u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:plumbob-sketch" /></template>
