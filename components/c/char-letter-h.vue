<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ypj_w1bom.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ypj_w1bom"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-h" /></template>
