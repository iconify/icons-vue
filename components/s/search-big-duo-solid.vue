<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r4qg4-hck.css';
import '../../css/a/amwsk3_we.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r4qg4-hck"/><path class="amwsk3_we"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:search-big-duo-solid" /></template>
