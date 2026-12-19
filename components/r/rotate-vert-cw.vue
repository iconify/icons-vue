<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qj9qrybbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qj9qrybbd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-vert-cw" /></template>
