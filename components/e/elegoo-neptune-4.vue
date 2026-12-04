<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fzm8kpbrc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fzm8kpbrc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:elegoo-neptune-4" /></template>
