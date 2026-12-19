<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgokw9e5w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgokw9e5w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:basket" /></template>
