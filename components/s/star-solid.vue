<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mvf6f5bqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mvf6f5bqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:star-solid" /></template>
