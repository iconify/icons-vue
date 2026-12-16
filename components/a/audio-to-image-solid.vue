<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wfur85a4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wfur85a4z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:audio-to-image-solid" /></template>
