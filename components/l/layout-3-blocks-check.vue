<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zl1ftibro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zl1ftibro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-3-blocks-check" /></template>
