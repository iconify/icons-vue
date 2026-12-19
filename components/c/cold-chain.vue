<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xcps8vuzd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xcps8vuzd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:cold-chain" /></template>
