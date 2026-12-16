<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/smle_5b7q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="smle_5b7q wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:motorcycle-gloss" /></template>
