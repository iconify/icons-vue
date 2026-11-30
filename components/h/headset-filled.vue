<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gakjz0bue.css';
import '../../css/w/wraebz6aq.css';
import '../../css/v/vktdhdc-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gakjz0bue"/><path class="wraebz6aq"/><path class="vktdhdc-c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:headset-filled" /></template>
