<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkzv_j0bg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dkzv_j0bg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-curly-more" /></template>
