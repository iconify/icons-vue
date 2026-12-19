<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_7h3rboa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_7h3rboa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-star" /></template>
