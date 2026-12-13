<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j3_2ehskh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j3_2ehskh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:opera-solid" /></template>
