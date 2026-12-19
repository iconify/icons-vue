<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t9vjnst4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t9vjnst4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-user-plus" /></template>
