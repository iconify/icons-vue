<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/swfhx5bqf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="swfhx5bqf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:minus-square-solid" /></template>
