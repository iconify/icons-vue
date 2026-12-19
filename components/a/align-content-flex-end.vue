<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/arqh0ngrj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="arqh0ngrj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-content-flex-end" /></template>
