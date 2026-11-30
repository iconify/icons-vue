<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qrdkxql4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qrdkxql4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:opencv-logo-filled" /></template>
