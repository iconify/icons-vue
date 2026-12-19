<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eula_ubzl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eula_ubzl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-block-align-vert-center" /></template>
