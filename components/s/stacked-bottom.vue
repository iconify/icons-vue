<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zli0jc2qt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zli0jc2qt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-bottom" /></template>
