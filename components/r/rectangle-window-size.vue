<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vq_5psb8u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vq_5psb8u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-window-size" /></template>
