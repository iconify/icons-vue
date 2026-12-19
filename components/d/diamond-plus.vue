<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c4e0y1bnf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c4e0y1bnf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-plus" /></template>
