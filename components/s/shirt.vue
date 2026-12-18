<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jqo1wib6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jqo1wib6v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:shirt" /></template>
