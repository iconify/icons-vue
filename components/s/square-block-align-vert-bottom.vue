<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xtdxk8oqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xtdxk8oqi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-block-align-vert-bottom" /></template>
