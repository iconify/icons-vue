<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ful9shxka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ful9shxka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-3-columns-2-rows" /></template>
