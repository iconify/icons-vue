<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r26dbc8ng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r26dbc8ng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:stop" /></template>
