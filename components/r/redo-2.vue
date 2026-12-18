<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfdldurws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfdldurws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:redo-2" /></template>
