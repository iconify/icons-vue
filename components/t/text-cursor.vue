<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vqqp05b5l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vqqp05b5l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:text-cursor" /></template>
