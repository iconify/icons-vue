<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u6qrhxbkl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u6qrhxbkl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-plus-minus" /></template>
