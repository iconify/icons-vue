<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3v7wu5rb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u3v7wu5rb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-block-align-horiz-center" /></template>
