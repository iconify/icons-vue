<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qblj-89nu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qblj-89nu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-video-ai" /></template>
