<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dzln8tfma.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dzln8tfma"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-rhombus" /></template>
