<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yvx6omsue.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="yvx6omsue"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:database-plus-thin" /></template>
