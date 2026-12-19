<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/et6e2ebok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="et6e2ebok"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-vert-start" /></template>
