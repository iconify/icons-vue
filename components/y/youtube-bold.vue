<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c4x5xxbni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c4x5xxbni"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:youtube-bold" /></template>
