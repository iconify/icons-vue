<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j8sbe7beq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j8sbe7beq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:house-plus-center" /></template>
