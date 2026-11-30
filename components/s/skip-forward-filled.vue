<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/ntoht9b2i.css';
import '../../css/i/ie1fkab5w.css';
import '../../css/g/gg6jr8oaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ntoht9b2i"/><path class="ie1fkab5w"/><path class="gg6jr8oaf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:skip-forward-filled" /></template>
