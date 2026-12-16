<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yt70gaczl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yt70gaczl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:microphone-off" /></template>
