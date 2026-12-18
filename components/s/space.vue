<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eq2-eabpj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eq2-eabpj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:space" /></template>
