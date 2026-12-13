<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cq_ht9_kc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cq_ht9_kc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:qwen-solid" /></template>
