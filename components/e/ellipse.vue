<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vmmw2acvd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vmmw2acvd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ellipse" /></template>
