<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tiaw5qenc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tiaw5qenc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:video-camera-off" /></template>
