<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zqa9snfih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zqa9snfih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-horiz-bc" /></template>
