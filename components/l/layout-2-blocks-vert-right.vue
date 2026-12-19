<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z6tezkbcj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z6tezkbcj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-blocks-vert-right" /></template>
