<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sjmsgdcug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sjmsgdcug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:camera-more" /></template>
