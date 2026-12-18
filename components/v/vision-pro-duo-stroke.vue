<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k-4-xw2vb.css';
import '../../css/v/v4w7ql_if.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k-4-xw2vb"/><path class="v4w7ql_if"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:vision-pro-duo-stroke" /></template>
