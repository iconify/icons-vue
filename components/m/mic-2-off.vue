<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9idvmbuj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s9idvmbuj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mic-2-off" /></template>
