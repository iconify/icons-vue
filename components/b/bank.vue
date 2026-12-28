<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ylmn7mbhh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ylmn7mbhh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:bank" /></template>
