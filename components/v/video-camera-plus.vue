<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vw289p62f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vw289p62f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:video-camera-plus" /></template>
