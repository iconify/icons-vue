<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h-f1i3fzp.css';
import '../../css/u/uy8i-x-yx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-f1i3fzp"/><path class="uy8i-x-yx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:first-aid-contrast" /></template>
