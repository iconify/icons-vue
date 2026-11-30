<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bd1f240es.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bd1f240es"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jekyll-logo" /></template>
