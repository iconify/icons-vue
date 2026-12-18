<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eq0x5bw-p.css';
import '../../css/x/x9he-gfvq.css';
import '../../css/m/m0mm7cbea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eq0x5bw-p"/><path class="x9he-gfvq"/><path class="m0mm7cbea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-file-duo-solid" /></template>
