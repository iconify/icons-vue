<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ggim-7wxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ggim-7wxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:minus-square" /></template>
