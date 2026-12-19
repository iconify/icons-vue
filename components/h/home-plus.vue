<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_k05qxit.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_k05qxit"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-plus" /></template>
