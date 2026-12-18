<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qej3_2w5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qej3_2w5j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lock-open" /></template>
