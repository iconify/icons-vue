<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/pcxwb6kiz.css';
import '../../css/x/x5ipc682a.css';
import '../../css/x/x7w_abykk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="pcxwb6kiz"/><path class="wm-shadow x5ipc682a"/><path class="x7w_abykk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-big-left-engrave" /></template>
