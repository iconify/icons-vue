<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c99_0mb4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c99_0mb4i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:broom" /></template>
