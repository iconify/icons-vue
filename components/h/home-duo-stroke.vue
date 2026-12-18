<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zrk78qizg.css';
import '../../css/e/e3kqj2kge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zrk78qizg"/><path class="e3kqj2kge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-duo-stroke" /></template>
