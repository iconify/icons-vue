<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmzfv2reo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmzfv2reo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="codex:flame" /></template>
