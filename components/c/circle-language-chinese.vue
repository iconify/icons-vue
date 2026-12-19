<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/alglo4bvm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="alglo4bvm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-language-chinese" /></template>
