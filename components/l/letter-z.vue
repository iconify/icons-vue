<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lan1ay_zu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lan1ay_zu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-z" /></template>
