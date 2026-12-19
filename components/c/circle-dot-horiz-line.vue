<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qrrc88b-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qrrc88b-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-horiz-line" /></template>
