<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bs7ovbmmc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bs7ovbmmc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:trigram-earth" /></template>
