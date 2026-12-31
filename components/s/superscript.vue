<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s6bt657ea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s6bt657ea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:superscript" /></template>
