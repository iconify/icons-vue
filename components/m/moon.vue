<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jypvo646i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jypvo646i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:moon" /></template>
