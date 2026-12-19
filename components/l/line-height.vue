<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ut2nizz_k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ut2nizz_k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-height" /></template>
