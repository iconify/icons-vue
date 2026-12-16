<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/msku0ccwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="msku0ccwy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tram-front-gloss" /></template>
