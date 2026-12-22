<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ewu515lpx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ewu515lpx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:sunset-filled" /></template>
