<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qdtd7vh6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qdtd7vh6z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:trigram-water" /></template>
