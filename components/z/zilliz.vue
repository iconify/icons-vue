<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lu55wnw4g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lu55wnw4g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:zilliz" /></template>
