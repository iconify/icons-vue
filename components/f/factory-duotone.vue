<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n2gwj9b2x.css';
import '../../css/t/t9vny28ww.css';
import '../../css/r/rvtuvmt4n.css';
import '../../css/t/to-g7feek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n2gwj9b2x"/><path class="t9vny28ww"/><path class="rvtuvmt4n"/><path class="n2gwj9b2x"/><path class="to-g7feek"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:factory-duotone" /></template>
