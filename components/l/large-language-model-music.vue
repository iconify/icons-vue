<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a2b4rnb-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a2b4rnb-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:large-language-model-music" /></template>
