<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/txzrf0b5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="txzrf0b5k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webrtc-logo" /></template>
