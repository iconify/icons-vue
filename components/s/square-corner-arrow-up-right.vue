<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bl9kxgb0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bl9kxgb0q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-corner-arrow-up-right" /></template>
