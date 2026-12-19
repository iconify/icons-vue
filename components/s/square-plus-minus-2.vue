<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h-hc94bcz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-hc94bcz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-plus-minus-2" /></template>
