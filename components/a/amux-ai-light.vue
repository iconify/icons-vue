<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v758ezbaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":120,"height":90};
const content = `<path class="v758ezbaf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:amux-ai-light" /></template>
