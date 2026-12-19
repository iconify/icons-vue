<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cc81qgbyx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cc81qgbyx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-horiz-tidy-up" /></template>
