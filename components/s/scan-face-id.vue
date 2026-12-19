<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m4_ramb2p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m4_ramb2p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-face-id" /></template>
