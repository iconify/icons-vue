<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z6jb7d--e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z6jb7d--e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:audio-to-video-solid" /></template>
