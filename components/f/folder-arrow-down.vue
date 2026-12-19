<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s8z4j_8oh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s8z4j_8oh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-arrow-down" /></template>
