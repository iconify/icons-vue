<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k1_6c24cg.css';
import '../../css/w/w2stslb4j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k1_6c24cg"/><path class="w2stslb4j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:file-duo-stroke" /></template>
