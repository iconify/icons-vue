<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g3ux0eefa.css';
import '../../css/s/sce3hjb8u.css';
import '../../css/a/a3ze37fox.css';
import '../../css/s/s3rf7pb2p.css';
import '../../css/n/n_h7wjo6c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g3ux0eefa"/><path class="sce3hjb8u wm-s"/><path class="a3ze37fox wm-s"/><path class="s3rf7pb2p"/><path class="n_h7wjo6c wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:door-lock-duo" /></template>
