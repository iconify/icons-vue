<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vh7rsbm7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vh7rsbm7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:feather-pen-ai" /></template>
