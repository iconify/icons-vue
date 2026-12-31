<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uy5x7r9xt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uy5x7r9xt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users-code" /></template>
