<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ggbd8-uot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ggbd8-uot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:drum-fill" /></template>
