<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qqd8qq7th.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qqd8qq7th"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-input-gloss" /></template>
