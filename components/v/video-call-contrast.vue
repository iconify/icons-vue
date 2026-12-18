<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_-_5ubnk.css';
import '../../css/g/gqu9f-bjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_-_5ubnk"/><path class="gqu9f-bjl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:video-call-contrast" /></template>
