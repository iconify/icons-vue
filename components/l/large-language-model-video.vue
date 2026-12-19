<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u1siql4ty.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u1siql4ty"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:large-language-model-video" /></template>
