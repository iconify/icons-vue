<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s3rf7pb2p.css';
import '../../css/n/n_h7wjo6c.css';
import '../../css/a/a3ze37fox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s3rf7pb2p"/><path class="n_h7wjo6c wm-a"/><path class="a3ze37fox wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:door-lock" /></template>
