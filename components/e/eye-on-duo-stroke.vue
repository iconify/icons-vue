<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i1o95zhko.css';
import '../../css/l/losky_bho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i1o95zhko"/><path class="losky_bho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eye-on-duo-stroke" /></template>
