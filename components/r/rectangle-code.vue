<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jlhh6zy1e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jlhh6zy1e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-code" /></template>
