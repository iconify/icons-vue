<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iiiq1-4zb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iiiq1-4zb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:history-pause-solid" /></template>
