<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lt6busmqi.css';
import '../../css/u/urpnajb8c.css';
import '../../css/l/lalgynafb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lt6busmqi"/><path class="urpnajb8c"/><path class="lalgynafb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:skip-back-filled" /></template>
