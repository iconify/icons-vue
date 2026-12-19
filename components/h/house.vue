<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zrkwe3-kr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zrkwe3-kr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:house" /></template>
