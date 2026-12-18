<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f0200--8n.css';
import '../../css/z/z-12d-87v.css';
import '../../css/v/vrmvnv57k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f0200--8n"/><path class="z-12d-87v"/><path class="vrmvnv57k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:troubleshoot-duo-stroke" /></template>
