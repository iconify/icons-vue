<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hro7f_bgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hro7f_bgc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="simple-icons:qwen" /></template>
