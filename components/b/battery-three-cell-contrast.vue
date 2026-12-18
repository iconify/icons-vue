<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i5552j0yx.css';
import '../../css/t/tvvyx6pxk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i5552j0yx"/><path class="tvvyx6pxk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:battery-three-cell-contrast" /></template>
