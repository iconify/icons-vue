<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lu1th4bpj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lu1th4bpj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-text-align-top-center" /></template>
