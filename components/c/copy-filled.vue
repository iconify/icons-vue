<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xvp0-sbkg.css';
import '../../css/g/ghlryvb3p.css';
import '../../css/d/duzqd2l4s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xvp0-sbkg"/><path class="ghlryvb3p"/><path class="duzqd2l4s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:copy-filled" /></template>
