<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w6-e1vkxt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w6-e1vkxt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:boolean-subtract-back" /></template>
