<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/voj8cbqqc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="voj8cbqqc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:drop-outline" /></template>
