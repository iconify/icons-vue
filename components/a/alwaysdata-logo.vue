<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bbbwu_b5p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bbbwu_b5p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alwaysdata-logo" /></template>
